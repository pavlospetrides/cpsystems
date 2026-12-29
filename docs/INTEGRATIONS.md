# Device integration design

## 1. Compatibility policy
Wi-Fi is a connection medium, not a generic control API. The supported catalog must identify exact model, firmware, protocol generation, capability mapping, onboarding prerequisites, physical offline behavior and hardware/installation evidence. Unknown devices must never be shown as guaranteed compatible.

| Priority | Integration | Transport | Scope |
|---|---|---|---|
| Initial #1 | Zigbee | Zigbee radio via coordinator + Zigbee2MQTT/MQTT | Primary |
| Initial #2 | Tasmota | Wi-Fi + LAN MQTT | Preinstalled/approved firmware devices |
| Initial #3 | Shelly | Wi-Fi or Ethernet + local API/MQTT | Verified generation/model |
| Deferred | Sonoff eWeLink LAN | Wi-Fi + supported LAN mechanisms | Outside initial release; separately approved model-specific research only |
| Later | Matter | IP via Wi-Fi/Ethernet or Thread | Controller and Thread infrastructure as applicable |
| Later | Tuya/Smart Life | Wi-Fi; documented or otherwise authorized compatible local/cloud integration | Local preference; cloud opt-in and explicit limitations |
| Later | KinCony | Ethernet/MQTT or approved local protocol | Panel-mounted I/O; separate electrical/safety design |
| Optional | Cloud webhooks/IFTTT | Internet | Not part of offline control guarantee |

Only Zigbee, Tasmota and Shelly are in the initial release. The other rows are deferred research, not selectable options, dependencies or pilot blockers. Manufacturer branding is independent of the adapter: compatible Sonoff/Tuya-branded Zigbee devices or devices with approved Tasmota firmware can qualify under those integrations.

## 2. Zigbee (primary)
Zigbee2MQTT runs on the Pi, connected to the local MQTT broker. It communicates with a compatible coordinator; the coordinator creates/manages the Zigbee radio network. Zigbee endpoints and routers communicate over Zigbee radio, not Wi-Fi or IP.

### Coordinator setup
- Prefer Ethernet/PoE candidate SMLIGHT SLZB-06 or a verified alternative. Coordinator connects to the household's router/switch by Ethernet and is positioned for radio coverage. PoE requires compatible powered networking equipment; non-PoE power follow model instructions. Pi connects to the same reachable LAN using Ethernet or Wi-Fi. DHCP reservation recommended.
- Support USB fallback: compatible dongle, stable Linux device path where available, approved extension away from USB 3 interference; verify access permissions.
- Discovery is best effort; always provide manual IP/hostname, TCP port, adapter type and USB device selection according to verified hardware. Candidate example: 192.168.1.101:6638; not universal.
- Backend provisions config atomically, establishes broker credentials, validates driver is actually ready (not merely port open), checks network identity, surfaces precise errors, and preserves existing network state. Use model-specific verified configuration from official documentation. Never reset a network on repeated wizard entry.
- One active coordinator per Zigbee network. Initial CPsmart scope is one Zigbee network per home; do not add one coordinator per room/floor to extend coverage.
- Select channel considering local 2.4 GHz interference during new commissioning. Protect network keys and administrator settings. Never force existing paired devices to rejoin by casually modifying keys/channel/network identity.

### Repeaters / mesh
- Zigbee router/repeater can be dedicated extender, compatible USB-powered repeater or permanently powered Zigbee plug (respect its physical electrical suitability). Not all mains-powered devices are routers, and battery devices generally do not route; verify reported device type.
- Install after coordinator is operational, during Step 3.2 before normal device commissioning. A repeater must receive usable radio signal and be placed strategically (e.g. stair landing) to reach the next floor.
- Installer opens timed Zigbee joining, powers device and activates its model-specific pairing mode if necessary. CPsmart discovers, verifies router type, assigns infrastructure label/location, observes availability and available link/route metrics, and closes joining. Repeat for more routers as necessary; optional in small homes. No Wi-Fi credentials or IP needed.
- Mesh chooses paths dynamically. Do not promise endpoints bind to the closest router or guarantee coverage from one LQI sample; diagnostics and practical communication tests matter. Do not turn routing plugs off at their supply. Later addition/replacement supported from authorized installer UI.

### End-device pairing (Step 5)
New unpaired devices might enter pairing on power-up, or need a model-specific button/reset sequence. Power alone does not guarantee joining. After one successful pairing, devices retain network information and should automatically reconnect to the same available network after power loss; validate on exact hardware. Factory reset or a new/lost network may require pairing/recovery. Avoid resetting already commissioned devices merely to discover them.

Provide Single Pairing and Batch Pairing. Single pairs one device; batch allows several devices within a bounded user-controlled window and displays individual outcomes. Do not allow arbitrary permanent joining. Show pending interview, supported, unsupported, duplicate, failed, timeout and retry states. Finish/cancel/timeout/restart closes joining. Keep already successfully enrolled devices on failure; re-discovery is idempotent. Verify support by adapter metadata and actual command/report acceptance.

Use backend-controlled subscriptions to discovery/interview, reported availability and state events; translate to normalized entities. Do not rely on topic names as permanent device identity. Map multi-gang endpoints independently; unsupported models remain unassigned with reason. Keep Zigbee2MQTT config/data and coordinator/network backup protected.

Acceptance: real router joins, a real switch pairs and reports each channel, software commands work, manual presses update all clients, network remains after restart, repeater/outage behavior documented, and internet disconnection does not break local control.

## 3. Tasmota
Tasmota is firmware, typically on Wi-Fi devices; it is not itself a radio protocol. Prefer compatible switches shipped with approved firmware, not arbitrary conversion. Devices establish Wi-Fi connectivity and local MQTT configuration first; a scan of Wi-Fi devices is not enough.

Step 3 prepares broker endpoint, authentication and adapter health. Step 5 guides per-device commissioning per model, including joining LAN, unique MQTT credentials/topics and status discovery. Prefer supported authenticated discovery/status mechanisms; provide manual registration fallback. Verify topic/identity mapping, commands, status reports, availability (including LWT where supported), and each relay endpoint. Use broker ACLs and no anonymous shared default credentials. Do not auto-flash unknown hardware or assume all switch models are safely flashable. No retained actuator commands. Confirm actual state after command or manual actuation. Test DHCP change, broker loss, Pi restart and no internet.

Illustrative MQTT contract for a verified device using default Tasmota prefixes and topic kitchen_switch: publish ON to cmnd/kitchen_switch/POWER, observe stat/kitchen_switch/POWER (or RESULT) and reconcile the reported state. For a configured multi-relay device, use the actual POWER1, POWER2, etc. mapping. Do not retain actuator commands; require actual device state feedback. See https://tasmota.github.io/docs/MQTT/ .

## 4. Shelly
Shelly is a manufacturer, not a generic Wi-Fi standard. Candidate devices include retrofit relay Shelly 1 Mini family, 2PM family and DIN-rail Pro models. Actual version/suitability must be verified; certain Pro devices can use Ethernet. Prefer documented local API; support MQTT where appropriate. Separate generations with differing interfaces behind one adapter contract. Discover known candidates through supported LAN mechanisms, with manual address entry as fallback. Verify credentials and stable device identity; device may require initial Wi-Fi setup, device-local configuration or supported provisioning steps. Normalize switches/relay channels and availability; do not assume cover/energy operations are present just because the device is Shelly. Verify bidirectional state, physical control, restart and offline internet.

For a verified Shelly Gen2+ switch, an example RPC request is `{"method":"Switch.Set","params":{"id":0,"on":true}}`; use Switch.GetStatus for reported state and the actual component IDs of the device. Gen1 and other device generations may need different APIs, which must be handled within the Shelly adapter. See https://shelly-api-docs.shelly.cloud/gen2/ComponentsAndServices/Switch/ .

## 5. Sonoff eWeLink LAN — deferred, not part of initial release
Do not implement this integration, expose it in the initial setup wizard, or require it for any initial phase or pilot. The following notes are background for future founder-approved research only.
Support only verified model/firmware combinations with a documented/authorized local control path. Not every Sonoff Wi-Fi device supports suitable LAN control. Some models need initial vendor app provisioning, credential/key/account setup or cloud involvement. Make such dependencies explicit per model; no vendor cloud dependence for approved core day-to-day control. Do not reverse engineer private account credentials or bypass security. A Sonoff Zigbee product belongs to the Zigbee adapter, not this Wi-Fi adapter. Unsupported or cloud-only variants must not falsely show LAN support.

If this integration is approved in a future release, its own commissioning flow would validate authorization/configuration and device registration. Test permitted local state/events, multi-channel behavior, physical control and true internet outage. If a candidate cannot meet these requirements, defer it and document why; do not advertise blanket Sonoff compatibility.

## 6. Future extensions
- Tuya/Smart Life: only models with validated authorized control; differentiate local vs optional cloud setup/control and credentials. Cloud support is not equivalent to offline capability.
- Matter: add a dedicated controller and commissioning workflow; verify Matter device capabilities, fabric persistence, operational network discovery and security. Matter over Thread requires suitable Thread border router infrastructure; a Zigbee coordinator is not automatically a Thread border router.
- KinCony: separate adapter for approved local I/O interfaces. Physical inputs/outputs and feedback mapping must be designed with qualified electrical professionals; no direct unsafe mains assumptions.
- Cloud services: explicit user permission, isolated credentials, privacy review, clear offline limitations.

## 7. Catalog evidence template
Record manufacturer, SKU, firmware, hardware revision, radio/transport, onboarding instructions, adapter version, supported channels/capabilities, neutral/back-box/rating considerations, required vendor onboarding, physical control with network down, reported state behavior, actual tests (unit/sim/LAN/hardware), known limitations, source documentation, date and result. Only approved combinations appear in installer recommended catalog.

Implementation research starting points (verify latest docs before coding): https://www.zigbee2mqtt.io/ ; https://tasmota.github.io/docs/ ; https://shelly-api-docs.shelly.cloud/ ; https://mosquitto.org/documentation/ . Verify manufacturer documentation for the actual approved coordinator and device models. No claim is made that any current firmware has already been tested.
