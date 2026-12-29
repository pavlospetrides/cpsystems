# Installer first-run and maintenance workflow

## 1. User experience requirements
First boot (after OS startup) opens a secure Technician Setup Wizard. Technician works entirely from the CPsmart touchscreen or an authorized local installer UI. No shell, manual YAML or software download should be required for a normal installation. All selected integrations should be prepackaged in the supported image. Show only technologies actually available in that release; future integrations must be disabled/labeled not available, never simulated as working.

Wizard is a resumable state machine backed by the local database. Save validated inputs and real integration/device outcomes after every step. Support Back, Continue, Retry and Cancel where safe. Continue is enabled only when the required fields and real health gates pass; optional infrastructure may be skipped. If interrupted/rebooted, reopen the last incomplete step and re-check service health. Finish writes the explicit completed marker only after final validation; later boots load customer UI, not setup. Installer can reopen scoped maintenance screens at any time with authorization. No forced factory reset to add a device.

## 2. Step 1 — Welcome and network
- Welcome, language selection (Greek/English proposed), time zone, network connection status.
- Establish local installer/owner authorization securely without a universal password.
- Guide Ethernet or Wi-Fi connection; show assigned network address/reachability, no requirement to reach the Internet for local-only installation.
- Decide display/accessibility basics. Save settings; no credentials in logs, screenshots or repository.
- Gate: local core and database healthy, authorized installer session and required LAN available or explicit offline setup path for applicable hardware.

## 3. Step 2 — Select integrations
Present multi-select cards, not an exclusive radio list. Examples: Zigbee, Tasmota, Shelly, Sonoff LAN. One home can combine Zigbee lighting, Tasmota switches and Shelly relays. No separate generic Wi-Fi option implying universal control. Optional unsupported/future integrations are labeled unavailable.
- At least one supported integration for commissioning; allow explicit lab/demo mode only if clearly labeled and isolated.
- Show a short explanation, prerequisites and availability of each.
- Persist selection before continuing. Selection can be amended later without affecting other enrolled devices. Never wipe a configured integration because the selection screen is revisited.
- Gate: selection validated against installed/supported modules.

## 4. Step 3 — Configure integrations (dynamic)
Only selected supported integrations appear. Configuration and service readiness are automated by the backend with installer-friendly errors and manual fallback. Do not equate service process started with available device control. No end-device pairing for ordinary switches yet.

### Step 3.1 — Zigbee Coordinator
Applicable only when Zigbee selected. Choose Ethernet/PoE or USB. Ethernet: show discovered candidates if supported, then manual IP/hostname, TCP port and adapter configuration when needed. USB: discover supported serial devices and stable path. Actual model-specific transport values are verified, not universal constants.
- Check link, permissions, broker, Zigbee2MQTT driver readiness and network identity.
- Create network only on new, explicitly initialized installation. Resume existing network instead of resetting.
- Provide actionable error states: unreachable host, wrong adapter, port in use, invalid credentials, existing network mismatch, service failure.
- Save verified connection and configuration. Gate: coordinator and driver ready.

### Step 3.2 — Add Zigbee repeaters (before switches)
Display Add Repeater, existing router list, instructions and Skip/Continue (repeaters optional).
1. Technician chooses a powered location with existing Zigbee coverage (e.g. stair landing), plugs in a verified router/repeater.
2. Technician selects Add Repeater. CPsmart starts a bounded Permit Join session (proposed default 120 seconds, configurable within safe limits).
3. Technician activates model-specific pairing mode if not automatic on first power.
4. App displays searching, discovered, interviewing, router confirmed / unsupported / failed.
5. On successful router verification, save stable ID, name (e.g. Stair Repeater), provisional placement label and availability/link data where exposed. A provisional text label is used because home rooms are created at Step 4. Do not classify every powered device as a router.
6. Close pairing after single success, timeout or cancel. Repeat Add Repeater for as many as needed. Show last-known signal/availability and meaningful warnings, not a fictional coverage score. Retain already paired repeaters if later ones fail.
7. Test availability and radio reachability; if placement is poor, guide moving it closer to a working router/coordinator rather than blindly adding devices.

No Wi-Fi credentials, IP addresses or separate coordinator for each repeater. Zigbee mesh routing is automatic. Keep infrastructure devices out of ordinary light control UI. Repeater removal requires confirmation and explains possible coverage loss.

### Step 3.3 — Zigbee network verification
Review coordinator, router list and actual health. Close all joining windows. Verify selected network is ready for end-device onboarding. Coverage is provisional until the Step 7 end-device checks; not every location can be guaranteed from radio metrics alone. The installed software must support adding repeaters later.

### Tasmota configuration (if selected)
Prepare local Mosquitto with secure credentials, network endpoint and adapter subscriptions. Validate broker authentication and service readiness. Show the technician what must be provisioned on each device (Wi-Fi and MQTT) in Step 5. No expectation that all Wi-Fi devices are already configured or visible.

### Shelly configuration (if selected)
Enable the generation-aware local adapter, verify adapter/network readiness and required authorization options, provide manual discovery fallback. Initial device-specific Wi-Fi provisioning/registration belongs to Step 5; optionally pre-list reachable candidates without assigning them yet.

### Sonoff LAN configuration (if selected)
Enable only supported LAN implementation; disclose required provisioning/authorization/model limitations and handle rejection. No blanket local support or fake successful discovery. Prepare adapter for Step 5.

Gate: all selected integration services that are necessary for the planned installation have passed their real readiness checks, or technician explicitly removes/defer an integration with clear explanation. Never mark disabled or untested adapters as healthy.

## 5. Step 4 — Create Home
Create home name, one or more floors (e.g. Ground, First), rooms under floors. Permit renaming/reordering and validation against duplicates/invalid fields. Do not hard-code house layout. Room IDs remain stable. Optionally assign repeater provisional locations created in Step 3 to rooms/floors. Maintain safe handling of room deletion (reassign affected channels before deleting). Gate: home and at least one valid room saved.

## 6. Step 5 — Discover and pair devices
Present tabs/sections per enabled integration and an aggregated list. Distinguish discoverable network candidates, known commissioned devices, pending interview/provisioning and unsupported devices.

### Zigbee
- Single Pairing or Batch Pairing. Single closes on success; batch closes at explicit completion, timeout, cancellation or restart. New endpoints may enter pairing automatically when first powered; otherwise activate model-specific pairing mode. Power alone does not guarantee connection.
- Show each real result and supported capabilities; persist stable identity and endpoints once interview succeeds. Unsupported devices cannot be controlled; provide reason.
- Existing paired devices should reconnect without new pairing after a normal power failure (same network, sufficient coverage). Avoid automatic resets.

### Wi-Fi / Ethernet device integrations
Guide per-device provisioning where required; Tasmota Wi-Fi/MQTT details, Shelly model-specific local configuration, verified Sonoff LAN requirements. Once provisioned, discover or add manually and validate actual supported local operations. Never claim universal Wi-Fi scan/control.

Gate: no open pairing session, successfully enrolled devices persisted without duplicates, failures clearly separated. Require at least one verified controllable device for a normal initial commissioning; allow intentionally incomplete installation saved as draft, not finished.

## 7. Step 6 — Identify & assign
For each discovered compatible device:
1. Show physical device identity, model, number of supported independent endpoints and actual current status.
2. Installer starts a bounded identification session, then physically presses the target switch (or alternative supported identification method). Observe matching provider events; distinguish ambiguous simultaneous changes and ask for retry/manual selection. Do not assume every device emits button events; a relay state change may identify it when unambiguous. Do not toggle unknown or hazardous loads for identification.
3. Identify the channel (e.g. a three-gang unit exposes CH1, CH2 and CH3).
4. Set a human-readable name (e.g. Ceiling light, Cove light), assign room/floor through room ID, and choose supported device class.
5. Save per-endpoint assignments independently and persist existing progress. Multiple channels of one physical device may belong to different rooms.
6. Repeat for required endpoints. Optional unused endpoints can be explicitly left unassigned; do not silently create phantom switches.
Gate: all intended customer-visible channels uniquely identified and assigned; no unsupported capability advertised. Installer sees unresolved/unused items.

## 8. Step 7 — Test & finish
- Review structure, integrations, infrastructure and device/channel assignments.
- Verify actual status, expected safe ON/OFF commands and physical switch feedback in each intended room. Do not send all-on or uncontrolled commands; technician explicitly confirms safe test targets.
- Confirm local network/Internet-loss behavior for approved technology, check mesh reach, correct channel mapping, persistence and state synchronization. Recheck failures. Do not claim real hardware tests from UI only.
- Close commissioning, preserve secure configuration, record test outcomes and create protected backup if supported. Check local user/installer access and dashboard.
- Finish only with required gates passed and warnings reviewed; otherwise save an incomplete installation with clear blockers.

## 9. Normal use and later maintenance
On restart of completed installation, load customer dashboard. Authorized technician can manage integrations, add/remove coordinator (explicit migration/recovery), add repeaters, pair new devices, change rooms, rename channels, diagnose failures, export redacted logs and initiate backup/recovery. Same safe commissioning flow without re-running all setup. Customer cannot expose network keys or credentials, regenerate network, open pairing or bypass technician permissions. A factory reset requires explicit confirmation, data impact warning and appropriate authorization.

## 10. Wizard acceptance scenarios
- Clean boot -> multi-select -> only selected configuration shown -> room creation -> real pairing -> channel assignment -> final validation -> customer UI.
- Zigbee Ethernet and USB paths each on supported hardware; manual fallback; configuration retry preserves progress.
- Repeater: add, verify router type, name, optional skip, multiple devices, pairing timeout and close, add later.
- Batch pairing partial success persists; duplicate device not recreated; unsupported device cannot be actuated.
- Back/reload/reboot at each step preserves valid state; failure shows actionable cause; existing completed installation remains completed unless explicitly reset.
- Mixed integrations share one channel model and one UI. Manual press updates correct endpoint in wall panel and phone.
- Unauthorized local clients cannot change installation, open pairing or read credentials; setup cancellation does not leave join enabled.
