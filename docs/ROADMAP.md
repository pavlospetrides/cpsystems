# CPsmart implementation roadmap

This is the single ordered development roadmap. "Step" describes installer UI sequence, not a development phase. All phases below are initially planned/unverified. Earlier discussions used Phase 1/2/3 for integration priority; this document uses a more granular Phase 0–10 implementation order. Do not confuse these labels.

## Phase 0 — Project foundation
Goal: reproducible working local development app and supervised Pi baseline.
- Inspect repo and choose pinned toolchain/dependencies; scaffold minimal TypeScript backend, React app and shared contracts.
- Add database migrations, identity/state models, API authentication/roles baseline, configuration/secret handling and health endpoints.
- Install/configure local MQTT with authentication and no anonymous access; provide safe local fixtures.
- Define adapter contract, test adapters, normalized capabilities and state/event delivery.
- Provide developer setup commands, Pi ARM64 runtime/provisioning, systemd + kiosk startup plan, CI (lint, typecheck, unit tests, build).
- Exit: actual local app starts and reads/writes persistent test records; restart retains them; authenticated health checks; CI passes; Pi baseline installation confirmed separately. Document missing hardware and do not claim device support.

## Phase 1 — Zigbee vertical slice
Goal: real Zigbee switch operated end-to-end.
- Set up Zigbee2MQTT service and broker; configure supported Ethernet coordinator (primary) and USB path (fallback).
- Implement secure setup, adapter health, discovery, network identity persistence, time-limited joining and supported device catalog.
- Add repeaters before switches; verify router type, save placement and available diagnostics; optional skip and later addition.
- Pair one/multiple actual Zigbee switches, normalize endpoints and states; on/off, physical switch synchronization, offline/reconnection handling, duplicate prevention. Minimal functional GUI for discovery, pairing and control.
- Exit: real coordinator and repeater join; real multi-channel switch controls independently; manual presses update state; restart persists network and device identity; test Internet cut, network/coordinator outage and join timeout. Record specific hardware evidence; USB fallback validated separately, not assumed.

## Phase 2 — Tasmota integration
Goal: same experience for approved Wi-Fi/MQTT switches without Zigbee radio.
- Implement secure per-device commissioning, MQTT config/discovery/status, endpoint mapping, manual registration and health; physical and software control.
- Integrate with unified API/UI and normalized state. Ensure no retained actuator commands or stale replay.
- Exit: approved real Tasmota models (including multi-channel if available) successfully provision, control, report manual changes and recover from broker/device restart; no internet required for tested local control. Missing real hardware stays a blocker.

## Phase 3 — Shelly and verified Sonoff LAN
Goal: broaden compatible device catalog with local vendor integrations.
- 3A: Shelly adapter, generation-specific local API/MQTT mapping, discovery/manual address, credential handling and real relay tests.
- 3B: Sonoff LAN model research, authorized provisioning and local control validation; implement only verified supported model/firmware. If no approved model, explicitly defer rather than block safe core Zigbee/Tasmota/Shelly pilot or falsely support Sonoff.
- Test mixed installation where one room has different providers; one API, normalized state and no duplicate identity.
- Exit: real Shelly and any claimed Sonoff models pass model-specific LAN/no-internet tests; compatibility matrix and limitations documented. Sonoff is independently gated, not blanket support.

## Phase 4 — Technician Setup Wizard
Goal: full seven-step guided commissioning.
- Implement exact persisted/resumable flow in INSTALLER_WIZARD.md; multi-select technology cards, conditional Step 3, repeaters before end devices, room creation, single/batch pairing, channel identification and final acceptance.
- Package services in Pi image; technician not required to use terminal. Implement maintenance screen for adding more integrations/repeaters after commissioning.
- Exit: clean first boot on Pi, installer completes real mixed supported setup; restart at each step resumes; finished installation opens customer UI; unauthorized access blocked; join closes on all exit paths. Early phases may use basic setup screens; this phase completes the production workflow.

## Phase 5 — Customer GUI / mobile local access
Goal: practical, consistent day-to-day control.
- Wall panel landscape touchscreen and responsive web/PWA, light/dark direction, original minimal interface, large touch targets, accessibility, rooms and favorites, per-channel state and offline indicators.
- Shared authentication and live state across wall panel and phone; hide technician configuration from standard users.
- Exit: physical display and actual phone browser validated, same state on both after manual/remote changes and reconnect; no false successful status. Visual polish is secondary to functional reliability.

## Phase 6 — Local automation and scenes
Goal: useful everyday automation without mandatory cloud.
- Scenes (Home/Away/Movie/Sleep as configurable examples, not hardcoded actions), timers, schedules and basic event-based rules; per-capability validation.
- Timezone and missed-event behavior defined; no surprise execution after downtime; audit and error visibility. Prevent loops and constrain commands. Start with low-consequence supported lights/plugs.
- Exit: tests of schedule persistence, reboot, invalid targets, offline devices, manual override behavior and no unsafe stale commands. Real mixed-device scenario verified.

## Phase 7 — Security, reliability and operational hardening
Goal: robust appliance rather than a demo. Core security is required in every earlier phase, not deferred until now.
- Threat review, authenticated local API and sessions, broker ACL/isolation, protected credentials, update/rollback, backup/restore (including Zigbee network), service watchdog, log redaction/rotation and diagnostic UI.
- Test reboot/power interruption, internet/router/broker/coordinator outages, device failure, corrupt/inconsistent data recovery, migrations and resource usage. Further remote support only after explicit security/privacy approval; restrict customer consent/access.
- Exit: security and reliability regression suite, real Pi endurance and recovery report; approved backup restored without destroying network, no default credentials or unauthenticated privileged operations. No production deployment until explicitly approved.

## Phase 8 — Hardware / industrial design
Goal: engineered wall-panel enclosure and validated BOM.
- Prototype landscape custom enclosure, hidden cabling, mounting, active cooling, airflow, serviceability, thermal/continuous operation and display compatibility.
- Evaluate actual approved switches, suppliers, physical box/neutral compatibility in Cyprus, power and electrical safety by qualified personnel. Determine final storage, supply, dimensions and manufacturing process.
- Exit: measured thermal and mechanical results, documented safe install procedure, validated supplier SKUs and BOM, no unverified compliance claims. Hardware research may run earlier but final design depends on working system.

## Phase 9 — Pilot installation
Goal: end-to-end acceptance in a real representative home.
- Pilot installation by qualified technician using only normal wizard, test one/multiple floors with strategic repeaters; document coverage, pairing and mixed protocol reliability. Confirm owner handoff and recovery.
- Test everyday controls, physical switches during hub/LAN/internet loss, back-and-forth UI state, security, backups and recovery, ongoing maintenance and support.
- Exit: signed-off pilot checklist with actual limitations, device/firmware list, operational evidence, and unresolved blockers. No claim of market readiness with critical failures.

## Phase 10 — Commercial release
Goal: reviewed launch-ready CPsmart product.
- Final hardware and premium branded packaging, install instructions and user guide, support/returns/warranty policy, sourcing/pricing, licensing and any needed safety/conformity review for target jurisdictions.
- Release artifact versioning, tested installation and recovery, approved catalog, operational monitoring/maintenance, installer training.
- Exit: owner authorization and all applicable safety/compliance, reliability, support and commercial gates confirmed; no implied approval simply because software works.

## Parallel and future scope
Later additions may be planned after the initial local foundation is proven: Matter (including Thread where needed), Tuya/Smart Life, KinCony panel I/O, additional sensors, shutters, HVAC, energy, cameras and native apps. Each gets its own scoped roadmap extension, interface contract, real hardware matrix and exit criteria. No generic Wi-Fi control claim. Do not add IFTTT/cloud dependency to core control.

## Completion evidence record (per phase)
- Phase/status: planned, in progress, code complete, hardware verified, accepted (explicit).
- Git commit(s), scope, documented deviations and dependency versions.
- Automated commands and results (unit/simulated/CI).
- Hardware model/firmware, topology, test cases, date and actual outcome, with no sensitive household details.
- Failures, risks, deferred features, rollback/restore notes and explicit remaining blockers.
- Next phase recommendation.

## Current status / immediate next task
All phases planned; no real code or hardware evidence was present in the empty repository at specification initialization. Start Phase 0. First deliver a reproducible TypeScript local backend + simple UI, SQLite persistence, basic roles/health, MQTT and adapter interface/tests. After Phase 0 gates, work Phase 1 on a physical Raspberry Pi with a real coordinator, router and switch. Do not buy, deploy, flash or reset hardware as an agent without authorization.
