# CPsmart by CPU Clinic

CPsmart is a planned local-first, multi-protocol smart-home control system: a premium wall-mounted touchscreen running on Raspberry Pi, with one local control backend per home and a guided installer workflow. Customers control compatible devices without needing to understand their underlying protocols.

**Status:** product specification / pre-implementation. No application, supported device list, hardware acceptance, certification or commercial release has been verified yet.

## Start here (humans and coding agents)

- [AGENTS.md](AGENTS.md) — mandatory project workflow and engineering guardrails.
- [Product specification](docs/PRODUCT_SPEC.md) — goals, product scope, roles and hardware.
- [System architecture](docs/ARCHITECTURE.md) — software stack, boundaries, data, API and reliability.
- [Device integrations](docs/INTEGRATIONS.md) — Zigbee, Tasmota and Shelly (the three approved initial integrations), plus deferred options.
- [Installer wizard](docs/INSTALLER_WIZARD.md) — exact first-run workflow, including repeaters and pairing.
- [Development roadmap](docs/ROADMAP.md) — ordered implementation phases and acceptance gates.
- [UI/UX specification](design/UI_SPEC.md) — premium touch-first wall panel and dedicated phone layout.
- [Interactive GUI reference](design/cpsmart-ui-prototype.html) — download and open locally to preview all 18 screens, both layouts and themes (simulated data only).

## Core direction

- Functionality and reliability first, visual polish and commercial packaging later.
- Local control without mandatory internet or vendor cloud for the initial supported catalog.
- Multiple technologies can coexist within the same home; Wi-Fi connectivity alone is not device compatibility.
- One local backend, normalized device/channel model and a real-time state shared by wall panel, mobile/web UI and installer UI.
- Physical switches must retain independent local control on approved models; never represent a simulated result as hardware verification.
- Begin with Phase 0 (foundation), then a real Zigbee vertical slice, then Tasmota and Shelly. The initial release is strictly limited to these three integrations; Sonoff/eWeLink LAN, Tuya, Matter, KinCony and other protocols require a separately approved roadmap extension.

The repository is currently public. Do not commit credentials, device network keys, customer information, private installation photos or production configuration. All example addresses and devices in the documentation are illustrative.

The repository name is `cpsystems`; the product is **CPsmart**. See the roadmap for the next implementation task.
