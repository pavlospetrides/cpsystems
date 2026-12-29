# CPsmart — agent instructions

## Required reading before changing code
1. [README.md](README.md)
2. [Product specification](docs/PRODUCT_SPEC.md)
3. [Architecture](docs/ARCHITECTURE.md)
4. [Integrations](docs/INTEGRATIONS.md)
5. [Installer wizard](docs/INSTALLER_WIZARD.md)
6. [Roadmap](docs/ROADMAP.md)
7. [UI/UX specification](design/UI_SPEC.md) and [interactive wall panel/mobile reference](design/cpsmart-ui-prototype.html) — design baseline, not production code.

Treat the latest explicit founder requirements as authoritative. The specs distinguish requirements from proposed implementation choices. Do not silently override requirements. If an existing implementation conflicts, inspect evidence and report the conflict before destructive changes.

## How to work
- Inspect the repository, branch, existing files, migrations, tests and uncommitted changes before work; do not assume any phase has been implemented.
- Implement the earliest incomplete development phase or the phase explicitly requested. Initial release scope is exactly Zigbee (Phase 1), Tasmota (Phase 2), and Shelly (Phase 3). The initial installer and supported catalog must expose only these integrations. No Sonoff/eWeLink LAN, Tuya, Matter, KinCony, or other integration code/UI unless the founder explicitly approves a separate roadmap extension. A compatible Sonoff-branded Zigbee or Tasmota device may still belong to its respective approved adapter; brand is not a protocol.
- Prefer small, working vertical slices. Functionality, security, persistence and real-device reliability precede decorative UI, packaging and production deployment.
- Keep provider-specific behavior inside integration adapters. UI consumes normalized capabilities, state and commands through the local backend. Do not hard-code specific vendors, switch gangs or room counts.
- Never claim support for all Wi-Fi or Zigbee products. Maintain model/firmware-specific evidence and explicit unsupported states; verify actual vendor docs and pinned versions before integrating.
- Never pretend a device connected, paired, changed state or survived a reboot because a mock test passed. Label test types: unit, simulated integration, LAN integration, real hardware, field acceptance.
- Use durable, transactional persistence and resumable/idempotent setup. Keep manual controls independent where device hardware supports it. Do not replay old actuator commands following an outage.
- Secure by default: authenticated local API, roles, unique credentials, restricted MQTT, time-limited joining, no open internet ports. Never commit secrets, Wi-Fi credentials, Zigbee network keys, customer data or real home IPs. Repository is public.
- Do not flash firmware, factory-reset devices, regenerate an existing Zigbee network, perform electrical work, merge/deploy production changes, or perform destructive data changes unless explicitly authorized. All mains work is for qualified personnel.
- Keep test/fixture modes isolated and clearly labeled, disabled in production builds. Handle offline, timeout, invalid data and reboot as normal conditions.
- Add tests for changed behavior and document manual hardware validation. Report exact commands, results, known limits, next steps and any changes to the specs.
- Update the phase evidence/checklist when completing a phase. A phase is not hardware-accepted until the stated hardware gates actually pass. Do not fabricate numbers or completion.
- No license has been selected. Do not add a license, claim open-source distribution rights or rebrand third-party products without founder review.

## Next action
Start Phase 0 in [docs/ROADMAP.md](docs/ROADMAP.md). Propose the minimal repository layout and establish a working local app, durable state, service health, tests and a reproducible Pi installation before integrating a real Zigbee switch.
