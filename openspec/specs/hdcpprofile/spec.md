# HdcpProfile Plugin Specification

## Overview

The **HdcpProfile** plugin (callsign `org.rdk.HdcpProfile`) is a WPEFramework (Thunder) plugin that
reports the HDCP (High-bandwidth Digital Content Protection) state of the device's default HDMI
video output and notifies clients when that state may have changed. It has no persistent state of
its own: all data is obtained on demand from the RDK DeviceSettings plugin over COM-RPC.

---

## Description

The plugin is split in two Thunder libraries:

| Library | Class | Role |
|---------|-------|------|
| `libWPEFrameworkHdcpProfile.so` | `HdcpProfile` (`IPlugin`, `JSONRPC`) | In-process shell. Registers JSON-RPC methods/events (generated `JHdcpProfile`), owns the connection to the implementation, forwards notifications as JSON-RPC events. |
| `libWPEFrameworkHdcpProfileImplementation.so` | `HdcpProfileImplementation` (`Exchange::IHdcpProfile`, `Exchange::IConfiguration`, `DSHelper`) | Business logic. Runs in the process selected by `root.mode`. Talks to DeviceSettings (`IDeviceSettingsVideoPort`, `IDeviceSettingsDisplay`). |

The JSON-RPC surface is defined by `Exchange::IHdcpProfile` (`entservices-apis/apis/HdcpProfile/IHdcpProfile.h`,
interface version 1.0.0) and documented in `entservices-apis/docs/apis/HdcpProfile.md`.

### Architecture

```
 JSON-RPC client / COM-RPC client
          │  org.rdk.HdcpProfile.getHDCPStatus / getSettopHDCPSupport
          ▼                                   ▲ onDisplayConnectionChanged
 ┌──────────────────────┐   Root<IHdcpProfile>   ┌────────────────────────────────┐
 │ HdcpProfile (plugin) │◄──────────────────────►│ HdcpProfileImplementation      │
 │  Notification sink   │   Register(INotif.)    │  _hdcpProfileNotification list │
 └──────────────────────┘                        │  DispatchJob → worker pool     │
                                                 └──────┬───────────────▲─────────┘
                                   COM-RPC (DSHelper)   │ queries       │ events
                                                        ▼               │
                                       ┌─────────────────────────────────────────┐
                                       │ DeviceSettings plugin                   │
                                       │  IDeviceSettingsVideoPort               │
                                       │    → OnHDCPStatusChange                 │
                                       │  IDeviceSettingsDisplay                 │
                                       │    → OnDisplayHDMIHotPlug               │
                                       └─────────────────────────────────────────┘
```

### Event flow

```
 DS OnDisplayHDMIHotPlug(0|1) ─┐
                               ├─► dispatchEvent(DISPLAYCONNECTIONCHANGED) ─► worker pool
 DS OnHDCPStatusChange(n)  ────┘                                                │
                                                                                ▼
                                                   GetHDCPStatusInternal()  (fresh DS query)
                                                                                │ ok
                                                                                ▼
                                          for each registered INotification: OnDisplayConnectionChanged(status)
                                                                                │
                                                                                ▼
                                          JHdcpProfile::Event::OnDisplayConnectionChanged → JSON-RPC subscribers
```

---

## Requirements

### Functional

| ID | Requirement |
|----|-------------|
| REQ-F-01 | The plugin MUST expose the JSON-RPC method `getHDCPStatus` (no parameters) under callsign `org.rdk.HdcpProfile`, returning `HDCPStatus` (object) and `success` (bool). |
| REQ-F-02 | `HDCPStatus` MUST contain `isConnected` (bool), `isHDCPCompliant` (bool), `isHDCPEnabled` (bool), `hdcpReason` (integer), `supportedHDCPVersion` (string), `receiverHDCPVersion` (string), `currentHDCPVersion` (string). |
| REQ-F-03 | The plugin MUST expose the JSON-RPC method `getSettopHDCPSupport` (no parameters), returning `supportedHDCPVersion` (string), `isHDCPSupported` (bool) and `success` (bool). |
| REQ-F-04 | The plugin MUST expose the JSON-RPC event `onDisplayConnectionChanged` carrying an `HDCPStatus` object, delivered to every registered `IHdcpProfile::INotification` and every JSON-RPC subscriber. |
| REQ-F-05 | `getHDCPStatus`, `getSettopHDCPSupport` and `Register` MUST return `Core::ERROR_NONE` on the normal path; a failure to read HDCP data from DeviceSettings is reported via `success=false` (see REQ-F-07), not via a non-zero `Core::hresult`. |
| REQ-F-06 | The plugin MUST NOT cache HDCP data: every `getHDCPStatus` call and every event dispatch MUST re-query DeviceSettings. |
| REQ-F-07 | `getHDCPStatus` MUST set `success=false` and leave the output untouched when: the default video-port name is empty; the cached video-port handle is `INVALID_DS_HANDLE`; `IDeviceSettingsVideoPort` cannot be acquired; or a `std::exception`/unknown exception is thrown. |
| REQ-F-08 | `getHDCPStatus` MUST derive its fields as defined in [Status derivation](#status-derivation). |
| REQ-F-09 | `getSettopHDCPSupport` MUST always return `success=true` and `isHDCPSupported=true`; `supportedHDCPVersion` MUST be `"2.2"` iff the DS-reported host protocol is `DS_HDCP_VERSION_2X`, otherwise `"1.4"` (including when DS is unavailable or the call fails). |
| REQ-F-10 | The plugin MUST register with DeviceSettings, for `IDeviceSettingsVideoPort::INotification` and `IDeviceSettingsDisplay::IDisplayHDMIHotPlugNotification`, under the client name `"HdcpProfile"` when DeviceSettings becomes active (`OnDeviceSettingsActivated`), and MUST unregister both when it deactivates (`OnDeviceSettingsDeactivated`) and in the destructor. |
| REQ-F-11 | An HDMI hot-plug event (connected **or** disconnected) and an HDCP status-change event MUST each trigger an asynchronous `onDisplayConnectionChanged` dispatch. The event payload MUST be a freshly queried status, not the DS callback argument. |
| REQ-F-12 | If the status re-query during dispatch fails, the event MUST NOT be sent (an error is logged). |
| REQ-F-13 | `Register` MUST add the notification once and `AddRef` it; registering the same pointer twice MUST be ignored (logged, `ERROR_NONE`). `Unregister` MUST `Release` and remove it, returning `ERROR_NONE`, or `ERROR_GENERAL` if it was not registered. |
| REQ-F-14 | The plugin MUST be configured via `IConfiguration::Configure`, which opens the DeviceSettings link (`DSHelper::Open(service, "HdcpProfile")`) and initialises the PowerManager interface (`org.rdk.PowerManager`, retry 25 × 200 ms). |

### Status derivation

Inputs come from `IDeviceSettingsVideoPort` on the default video port handle.

| Field | Rule |
|-------|------|
| `isConnected` | `IsVideoPortDisplayConnected`; default `false` if the call fails. |
| `hdcpReason` | Numeric `HDCPStatus` from `GetHDCPStatusOnVideoPort` (`DS_HDCP_STATUS_UNPOWERED` = 0 default if the call fails). |
| `isHDCPCompliant` | `isConnected && status == DS_HDCP_STATUS_AUTHENTICATED`; `false` if not connected. |
| `isHDCPEnabled` | If connected: `IsHDCPEnabledOnVideoPort` (initial value `true` if the call fails). If not connected: `false`. |
| `supportedHDCPVersion` | `GetHDCPProtocolVersionOnVideoPort`: `DS_HDCP_VERSION_2X` → `"2.2"`, anything else → `"1.4"`. Queried regardless of connection. |
| `receiverHDCPVersion` | `GetHDCPReceiverProtocolVersionOnVideoPort` (only when connected, else default `DS_HDCP_VERSION_MAX`): `2X` → `"2.2"`, else `"1.4"`. |
| `currentHDCPVersion` | `GetHDCPCurrentProtocolVersionOnVideoPort` (only when connected, else default `DS_HDCP_VERSION_MAX`): `2X` → `"2.2"`, else `"1.4"`. |

Individual DS call failures (non-`ERROR_NONE`) are logged and the corresponding default above is used; they do not make the overall call fail.

### Scenarios

**S-01 Display connected and authenticated**
- GIVEN DS reports connected, status `AUTHENTICATED`, protocols all `2X`, content protected
- WHEN `getHDCPStatus` is called
- THEN result is `{isConnected:true, isHDCPCompliant:true, isHDCPEnabled:true, hdcpReason:2, supportedHDCPVersion:"2.2", receiverHDCPVersion:"2.2", currentHDCPVersion:"2.2"}` and `success:true`

**S-02 Display not connected**
- GIVEN DS reports not connected
- WHEN `getHDCPStatus` is called
- THEN `isConnected:false`, `isHDCPCompliant:false`, `isHDCPEnabled:false`, receiver/current versions are `"1.4"`, `supportedHDCPVersion` reflects the host protocol, `success:true`

**S-03 DeviceSettings unavailable**
- GIVEN no default port name, invalid handle or `IDeviceSettingsVideoPort` unavailable
- WHEN `getHDCPStatus` is called
- THEN `success:false` and `Core::ERROR_NONE` is returned

**S-04 Host supports HDCP 1.x only**
- GIVEN DS host protocol is not `2X`
- WHEN `getSettopHDCPSupport` is called
- THEN `supportedHDCPVersion:"1.4"`, `isHDCPSupported:true`, `success:true`

**S-05 HDMI hot-plug**
- GIVEN a client registered for `onDisplayConnectionChanged`
- WHEN DS fires `OnDisplayHDMIHotPlug` (0 or 1)
- THEN the plugin re-queries HDCP status on a worker thread and delivers `onDisplayConnectionChanged` with the new status

**S-06 HDCP status change**
- GIVEN a registered client
- WHEN DS fires `OnHDCPStatusChange`
- THEN the plugin delivers `onDisplayConnectionChanged` with a freshly queried status

**S-07 Re-query fails during dispatch**
- GIVEN a hot-plug/HDCP event and DS cannot supply status
- THEN no `onDisplayConnectionChanged` is sent

**S-08 Duplicate register / unknown unregister**
- WHEN the same notification is registered twice THEN it is stored once
- WHEN an unknown notification is unregistered THEN `ERROR_GENERAL`

### Non-Functional

| ID | Requirement |
|----|-------------|
| REQ-NF-01 | COM-RPC calls to DeviceSettings during event handling MUST run on a Thunder worker-pool thread (`DispatchJob`), never on the DS callback thread. |
| REQ-NF-02 | The notification list MUST be protected by `_adminLock`. |
| REQ-NF-03 | `Initialize` MUST wait at most 5000 ms for the implementation root (`Root<IHdcpProfile>(…, 5000, "HdcpProfileImplementation")`). |
| REQ-NF-04 | On any `Initialize` failure the plugin MUST call `Deinitialize` and return a non-empty error string. |
| REQ-NF-05 | `Deinitialize` MUST release the implementation and expect `Core::ERROR_DESTRUCTION_SUCCEEDED`, warning on leak; it MUST terminate the remote connection if one exists. |
| REQ-NF-06 | If the out-of-process connection drops, `Deactivated` MUST submit a `DEACTIVATED/FAILURE` shell job. |

---

## Architecture / Design

- **Plugin shell** (`HdcpProfile`): `IPlugin` + `JSONRPC`; aggregates `IHdcpProfile`; inner `Notification` sink implements both `RPC::IRemoteConnection::INotification` and `IHdcpProfile::INotification` and converts `OnDisplayConnectionChanged` into `JHdcpProfile::Event::OnDisplayConnectionChanged`.
- **Initialize sequence**: `AddRef` shell → register connection notification → `Root<IHdcpProfile>` → `QueryInterface<IConfiguration>` + `Configure` → `Register(notification)` → `JHdcpProfile::Register`.
- **Implementation** (`HdcpProfileImplementation`): inherits `DSHelper` (from `DeviceSettingsInterface.h`) which handles the DeviceSettings activation lifecycle, sub-interface acquisition (`AcquireSubInterface<T>`), default port name and cached port handles.
- **Singleton pointer**: `_instance` is set in the constructor and cleared in the destructor.
- **Testability hooks**: `OnDisplayHDMIHotPlug(int)` and `OnHDCPStatusChange(int)` are public so L1 tests can simulate DS events without COM-RPC.
- **DS enum mapping**: `DS_HDCP_STATUS_UNPOWERED`=0, `AUTHENTICATED`=2; `DS_HDCP_VERSION_2X`=1, `DS_HDCP_VERSION_MAX`=2; hot-plug `CONNECTED`=0, `DISCONNECTED`=1.

---

## External Interfaces

### JSON-RPC (callsign `org.rdk.HdcpProfile`)

| Name | Kind | Params | Result / Payload |
|------|------|--------|------------------|
| `getHDCPStatus` | method | none | `{ HDCPStatus: {isConnected, isHDCPCompliant, isHDCPEnabled, hdcpReason, supportedHDCPVersion, receiverHDCPVersion, currentHDCPVersion}, success }` |
| `getSettopHDCPSupport` | method | none | `{ supportedHDCPVersion, isHDCPSupported, success }` |
| `onDisplayConnectionChanged` | event | — | `{ HDCPStatus: {…same as above…} }` |

Events triggered by the methods: none.

Example:
```
curl -H 'content-type:text/plain;' --data-binary '{"jsonrpc":"2.0","id":0,"method":"org.rdk.HdcpProfile.getHDCPStatus"}' http://127.0.0.1:9998/jsonrpc
```

### COM-RPC
- Provided: `Exchange::IHdcpProfile` (`ID_HDCPPROFILE`, notification `ID_HDCPPROFILE_NOTIFICATION`), `Exchange::IConfiguration`.
- Consumed: `Exchange::IDeviceSettingsVideoPort` (+`INotification`), `Exchange::IDeviceSettingsDisplay` (+`IDisplayHDMIHotPlugNotification`), `PowerManagerInterface` (`org.rdk.PowerManager`).

### Configuration
| Item | Source | Value |
|------|--------|-------|
| `callsign` | `HdcpProfile.config` / `.conf.in` | `org.rdk.HdcpProfile` |
| `precondition` | same | `Platform` |
| `autostart` | `PLUGIN_HDCPPROFILE_AUTOSTART` | default `"false"` |
| `startuporder` | `PLUGIN_HDCPPROFILE_STARTUPORDER` | optional, default empty |
| `root.mode` | `PLUGIN_HDCPPROFILE_MODE` | set by the integrating build (no default in this repo) |
| `root.locator` | `lib${PLUGIN_IMPLEMENTATION}.so` | `libWPEFrameworkHdcpProfileImplementation.so` |

---

## Performance

_Not applicable — no performance targets are defined in code or docs._ (Event handling is asynchronous; see REQ-NF-01.)

## Security

- The plugin is read-only: it exposes no setters and takes no input parameters.
- No credentials, persistent storage or file I/O.
- Calls into DeviceSettings are guarded with `try/catch` (`std::exception` and, in `GetHDCPStatusInternal`, `...`).
- Access control for the JSON-RPC endpoint is delegated to Thunder (not implemented here).

## Versioning & Compatibility

- Plugin version: `1.0.9` (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` in `HdcpProfile.cpp` and `HdcpProfileImplementation.cpp`).
- Interface version: `@json 1.0.0` (`IHdcpProfile.h`); API doc "Version 1.0.0".
- Thunder R4 supported via `USE_THUNDER_R4` (COM vs Protocols library; `DispatchJob::Create` proxy-cast variant).
- Output strings are limited to `"1.4"` and `"2.2"`.

## Conformance Testing & Validation

| Level | File | Cases |
|-------|------|-------|
| L1 | `Tests/L1Tests/tests/test_HdcpProfile.cpp` | `RegisteredMethods`, `getHDCPStatus_isConnected_false`, `getHDCPStatus_isConnected_true`, `getSettopHDCPSupport_Hdcp_v1x`, `getSettopHDCPSupport_Hdcp_v2x`, `onDisplayConnectionChanged`, `onHdmiOutputHDCPStatusEvent` |
| L2 | `Tests/L2Tests/tests/HdcpProfile_L2Test.cpp` | `GetSettopHDCPSupport_COMRPC`, `GetHDCPStatus_COMRPC`, `RegisterUnregister_COMRPC`, `OnDisplayConnectionChanged_HdmiHotplug_COMRPC`, `OnDisplayConnectionChanged_HdcpStatusChange_COMRPC` |

Requirement → test traceability (indicative):

| Requirement / Scenario | Tests |
|------------------------|-------|
| REQ-F-01..03, 08, 09 / S-01, S-02, S-04 | L1 `getHDCPStatus_*`, `getSettopHDCPSupport_*`; L2 `GetHDCPStatus_COMRPC`, `GetSettopHDCPSupport_COMRPC` |
| REQ-F-04, 11 / S-05, S-06 | L1 `onDisplayConnectionChanged`, `onHdmiOutputHDCPStatusEvent`; L2 `OnDisplayConnectionChanged_*` |
| REQ-F-13 / S-08 | L2 `RegisterUnregister_COMRPC` |
| REQ-F-07 / S-03, REQ-F-12 / S-07 | No dedicated test identified (see Open Queries) |

## Covered Code

- plugin/HdcpProfile.h:
    - HdcpProfile
    - HdcpProfile::Notification::OnDisplayConnectionChanged
    - HdcpProfile::Notification::Activated / Deactivated
    - Deactivated (private `HdcpProfile::Deactivated` declaration)
    - ~HdcpProfile (destructor declaration)
    - HdcpProfile::HdcpProfile / ~HdcpProfile
    - HdcpProfile::Initialize
    - HdcpProfile::Deinitialize
    - HdcpProfile::Information
    - HdcpProfile::Deactivated
- plugin/HdcpProfileImplementation.h:
    - HdcpProfileImplementation
    - HdcpProfileImplementation::DispatchJob
    - HdcpProfileImplementation::DSVideoPortNotification::OnHDCPStatusChange
    - HdcpProfileImplementation::DSDisplayHotPlugNotification::OnDisplayHDMIHotPlug
    - GetHDCPStatusInternal
    - InitializePowerManager
    - dispatchEvent
    - Dispatch
    - logHdcpStatus
    - onHdmiOutputHDCPStatusEvent
    - onHdcpProfileDisplayConnectionChanged
- plugin/HdcpProfileImplementation.cpp:
    - HdcpProfileImplementation::HdcpProfileImplementation / ~HdcpProfileImplementation
    - HdcpProfileImplementation::Configure
    - HdcpProfileImplementation::InitializePowerManager
    - HdcpProfileImplementation::OnDeviceSettingsActivated
    - HdcpProfileImplementation::OnDeviceSettingsDeactivated
    - HdcpProfileImplementation::Register / Unregister
    - HdcpProfileImplementation::GetHDCPStatus
    - HdcpProfileImplementation::GetHDCPStatusInternal
    - HdcpProfileImplementation::GetSettopHDCPSupport
    - HdcpProfileImplementation::OnDisplayHDMIHotPlug
    - HdcpProfileImplementation::OnHDCPStatusChange
    - HdcpProfileImplementation::onHdmiOutputHDCPStatusEvent
    - HdcpProfileImplementation::onHdcpProfileDisplayConnectionChanged
    - HdcpProfileImplementation::dispatchEvent / Dispatch
    - HdcpProfileImplementation::logHdcpStatus
- plugin/Module.h, plugin/Module.cpp:
    - Module definition (`MODULE_NAME`)
- plugin/CMakeLists.txt, plugin/HdcpProfile.config, plugin/HdcpProfile.conf.in:
    - Build targets, `autostart`/`startuporder`/`root` configuration
- Tests/L1Tests/tests/test_HdcpProfile.cpp:
    - HDCPProfileTest::RegisteredMethods
    - lock (local `std::unique_lock`/`lock_guard` on `deviceSettingsMutex` in the test fixture)
    - HDCPProfileTest::getHDCPStatus_isConnected_false / getHDCPStatus_isConnected_true
    - HDCPProfileTest::getSettopHDCPSupport_Hdcp_v1x / getSettopHDCPSupport_Hdcp_v2x
    - HDCPProfileEventTest::onDisplayConnectionChanged / onHdmiOutputHDCPStatusEvent
- Tests/L2Tests/tests/HdcpProfile_L2Test.cpp:
    - HdcpProfile_L2test::GetSettopHDCPSupport_COMRPC
    - HdcpProfile_L2test::GetHDCPStatus_COMRPC
    - HdcpProfile_L2test::RegisterUnregister_COMRPC
    - HdcpProfile_L2test::OnDisplayConnectionChanged_HdmiHotplug_COMRPC
    - HdcpProfile_L2test::OnDisplayConnectionChanged_HdcpStatusChange_COMRPC
    - HdcpProfile_L2test::WaitForRequestStatus
    - HdcpProfile_L2test::CreateHdcpProfileInterfaceObjectUsingComRPCConnection
    - WaitForRequestStatus (notification-sink helper that waits on a condition variable)
    - CreateHdcpProfileInterfaceObjectUsingComRPCConnection
    - ResetEvent (notification-sink helper)
    - GetLastHdcpStatus (notification-sink helper returning the last received `HDCPStatus`)
    - L2TestMocks (test fixture base class constructed by `HdcpProfile_L2test`)
    - lock (local `std::unique_lock` on `m_mutex` in the notification-sink helpers)
    - timeout (local `std::chrono::milliseconds` wait timeout in `WaitForRequestStatus`)

---

## Open Queries

- **Doc vs interface – `getSettopHDCPSupport` example**: `HdcpProfile.md` shows `"supportedHDCPVersion": 2.2` (number) while the interface and code use a string (`"2.2"`). Doc example should be fixed.
- **Doc vs interface – event example**: `HdcpProfile.md` `onDisplayConnectionChanged` example puts fields directly in `params`, whereas the parameter table (and the generated JSON-RPC) nests them under `HDCPStatus`. Which is authoritative?
- **Doc version**: doc says 1.0.0 (interface version); plugin version is 1.0.9. Confirm this distinction is intended.
- **`isHDCPSupported` is hard-coded `true`**: `GetSettopHDCPSupport` never reports `false`, even when DS is unavailable. Intended, or should it reflect real capability?
- **Unknown protocol → `"1.4"`**: `DS_HDCP_VERSION_MAX` / failed DS calls are reported as `"1.4"`, which may misrepresent an unknown state. Should an empty/`"unknown"` value be used?
- **Failure signalling**: `GetHDCPStatus` returns `ERROR_NONE` with `success=false`. Should a DS failure map to a non-zero `Core::hresult` (e.g. `ERROR_UNAVAILABLE`)?
- **`isHDCPEnabled` default when the DS call fails** is `true` (initial value), which is the opposite of the not-connected case. Intended?
- **`hdcpReason` semantics**: it carries the raw `DS_HDCP_STATUS_*` value; the meaning of each value is not documented in the API doc.
- **Event arguments ignored**: `OnHDCPStatusChange(int)` and `onHdmiOutputHDCPStatusEvent(int)` only log the argument; `OnDisplayHDMIHotPlug` treats connect and disconnect identically. Intentional design (always re-query)?
- **PowerManager usage**: `InitializePowerManager` creates `_powerManagerPlugin` but no code path in this repo uses it. Is the dependency still required?
- **`Initialize` error path**: when `Configure` fails or `IConfiguration` is missing, `Register`/`JHdcpProfile::Register` are still executed before `Deinitialize` runs. Confirm this ordering is acceptable.
- **`Information()` text** ("persist event data for monitoring applications") does not describe HDCP profiling.
- **Test gaps**: no L1/L2 test identified for REQ-F-07 (DS failure paths), REQ-F-12 (dispatch failure suppresses event) or duplicate `Register`.
- **`root.mode`** has no default in this repo; the expected deployment mode (in-process vs out-of-process) should be stated.
- **L2HALMockTests** only contain `HdmiCecSource`/`HdmiCecSink` cases (apparently copied); none target HdcpProfile.
- Reference doc path: the task named `hdcpprofile.md`; the actual file is `entservices-apis/docs/apis/HdcpProfile.md`.

## References

- `entservices-apis/docs/apis/HdcpProfile.md`
- `entservices-apis/apis/HdcpProfile/IHdcpProfile.h`
- `plugin/README.md`, `plugin/CHANGELOG.md`, `ARCHITECTURE.md`
- Thunder: https://rdkcentral.github.io/Thunder/

## Change History

- 2026-12-23 - openspec-explore - Initial spec generated from code, tests and API doc.
- 2026-12-23 - openspec-templater - Restructured to match spec template.
- 2026-12-23 - openspec-coverage - Extended Covered Code to header declarations and test helpers previously reported as orphaned.
