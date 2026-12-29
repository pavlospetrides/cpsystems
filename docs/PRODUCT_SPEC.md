# CPsmart product specification

Status: requirements and design baseline, not implementation evidence.

## 1. Vision
CPU Clinic wants to sell and install an integrated smart-home system, CPsmart, rather than a collection of unrelated vendor apps. A household has one local control backend. Users can use the wall panel, phone and computer to see rooms, control lights and devices, and eventually create automations. An installer configures the system through a guided interface without using terminal or editing configuration files.

The same installation may mix Zigbee devices, Tasmota Wi-Fi switches and Shelly relays. These are the three approved initial integrations. The software must be extensible: a new supported model or protocol should not require rewriting the customer UI.

## 2. Agreed product requirements
- Local-first control: internet loss must not break supported local operations when the required LAN, hub and devices still work. No compulsory vendor cloud or subscription for the core supported catalog.
- Premium purpose-built wall-mounted control panel, not a battery-powered consumer tablet. Minimal, architectural visual direction, landscape orientation, concealed cabling and restrained branding.
- Support diverse manufacturers and 1-, 2-, 3- and other channel configurations; no artificial limit to two or three switch types.
- First startup opens a technician setup wizard. Installer selects one or multiple technologies, configures only those integrations, builds the home and pairs/identifies devices. Repeaters are configured before end-device pairing.
- Existing installations remain usable after power loss; persisted setup is resumed if incomplete and the customer dashboard opens if complete.
- Installer can add integrations, repeaters, rooms and devices later without reinstalling.
- Customer sees human names (e.g. Kitchen ceiling), rooms and real device state, not MQTT topics, IP addresses or protocol details.
- Approve device models by compatibility and electrical suitability. Prefer wall switches that work physically even when the network/hub is down. Support retrofit relays where suitable rather than requiring replacement of every decorative switch.
- Functional prototype and reliability first, then polished customer UI and production hardware/packaging.

## 3. Product roles and surfaces
| Role | Surface | Responsibilities |
|---|---|---|
| Installer | Local technician UI | Commissioning, network setup, add/remove integrations, temporary joining, device assignment, diagnostics and backup/recovery. Requires authorization. |
| Owner/customer | Wall panel, responsive mobile/web | Control assigned devices, view rooms, favorite devices, scenes, timers, schedules and later automations; no technician secrets. |
| Support technician (later) | Authorized support interface | Customer-approved, time-limited remote diagnosis; auditable and revocable. |

The wall panel and phone are clients of the same backend. They are not independent controllers. Access to the local network is not sufficient authorization. A wall-panel session must be restricted to the household's authorized controls.

## 4. Initial hardware direction
| Component | Baseline / status |
|---|---|
| Compute | Raspberry Pi 5; RAM/storage capacity to be validated |
| Display | Raspberry Pi Touch Display 2, 7 inch, landscape; confirm actual panel resolution/orientation during prototype |
| Cooling | Raspberry Pi Active Cooler; thermal testing required |
| OS | Raspberry Pi OS 64-bit, desktop/kiosk baseline; verify stable supported release |
| Storage | microSD for prototype or SSD for durability; final storage/power design TBD |
| Power | Reliable permanent concealed power, appropriate Pi supply; qualified installer to design safe mounting and mains interface |
| Housing | Custom slim layered/graphite-style enclosure with asymmetric rear plate, subtle ventilation, engraved monochrome CPU Clinic mark; dimensions/thermal design not finalized |
| Network | Ethernet preferred for fixed equipment; Wi-Fi supported when reliable |
| Zigbee radio | External Ethernet/PoE coordinator preferred (candidate SMLIGHT SLZB-06); supported USB coordinator fallback |
| Zigbee mesh | One coordinator per Zigbee network; compatible permanently powered router/repeater(s) as needed |
| Initial lab devices | Two Zigbee touch switches, one Zigbee router/plug, two Tasmota switches, one Shelly relay; actual SKU/firmware must be validated |

No custom enclosure dimensions, supplier, production BOM, certification or specific switch model is final. Test actual wall boxes and local installation constraints in Cyprus (including depth, fixing geometry, neutral availability, electrical ratings and documented conformity). No assumption that every "EU" or "UK" product fits. Installer must verify suitability with qualified electrical personnel.

## 5. Scope and release boundaries
Initial implementation sequence: Zigbee vertical slice -> Tasmota -> Shelly -> complete installer wizard -> customer UI/automations -> hardening and pilot. Basic lighting, plugs and switches are the starting device classes. Detecting unknown or unsupported devices is not the same as controlling them.

Later candidate classes: blinds/rollers, HVAC, energy metering, environmental/occupancy sensors, water heating, cameras, security, irrigation and garage doors. Each requires a separate capability/safety review; never treat high-consequence actuators as ordinary lights. Sonoff/eWeLink LAN, Matter (Wi-Fi/Thread), Tuya/Smart Life, KinCony/panel-mounted I/O and cloud webhooks are deferred candidates, outside initial release scope. A Sonoff-branded device is not excluded if it independently qualifies under the approved Zigbee or Tasmota adapter.

Out of initial scope: universal Wi-Fi discovery/control, arbitrary firmware flashing, mandatory cloud platform, third-party cloud account scraping, fully native mobile apps, paid subscriptions, production remote access, automated electrical installation.

## 6. Commercial direction
Sell an integrated installation with premium packaging: high-quality monochrome rigid box or equivalent, protective molded insert for the actual CPsmart panel, separate mounting accessories, power/cables, quick-start card and product identification. Coordinator/repeater packaging may be separate. Proposed names CPsmart One, Connect, Extend, Touch and Home Kit are not final; do not imply third-party hardware is manufactured by CPU Clinic. Packaging sketches, materials, supplier relationships, costs, warranty, licensing, branding permissions and compliance require review before launch.

## 7. Definition of successful pilot
A technician can commission a real home from clean startup, configure selected integrations, install Zigbee repeaters, pair and name multi-channel switches, assign rooms, hand it over, and later add equipment. The system reflects physical and software control accurately, resumes after power/network interruption, operates locally without internet for the approved catalog, and clearly reports unavailable devices. Security, endurance, installation safety and real hardware evidence are required before commercial claims.
