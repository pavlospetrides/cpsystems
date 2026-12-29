# System architecture

## 1. Proposed implementation stack
These are working design choices, not a mandate to replace a sound existing implementation. Verify current versions, ARM64 compatibility and upstream licensing before adopting dependencies.

| Layer | Proposed technology |
|---|---|
| OS and service supervision | Raspberry Pi OS 64-bit, systemd |
| Backend | Node.js + TypeScript; small HTTP framework selected in Phase 0 |
| Frontend | React + TypeScript; responsive web/PWA, Chromium kiosk on the Pi |
| Persistence | SQLite with versioned migrations, transactional writes and backups |
| Local message broker | Eclipse Mosquitto MQTT with authentication and least-privilege ACLs |
| Zigbee driver | Zigbee2MQTT with supported coordinator |
| Real-time UI | HTTP API for queries/commands, authenticated WebSocket for state events |
| Versioning and CI | Git + GitHub Actions, pinned dependency lockfile |
| Remote support | Later, authenticated and consent-based VPN or equivalent; no public MQTT/API exposure |

Do not require internet at runtime. Development may download packages; the installer image should bundle pinned dependencies and supported integrations. Native mobile apps are later; the first mobile interface is responsive local web/PWA.

## 2. Topology
The initial product supports exactly three independent integration families: Zigbee, Tasmota, and Shelly. Deferred providers are not part of this runtime topology, installer, or acceptance gate.
```mermaid
flowchart TD
  Z[Zigbee switches and routers] <-->|Zigbee mesh| C[Ethernet or USB Coordinator]
  C <-->|TCP serial or USB| Z2M[Zigbee2MQTT]
  Z2M <-->|MQTT| M[Mosquitto]
  T[Tasmota Wi-Fi devices] <-->|MQTT over LAN| M
  S[Shelly Wi-Fi or Ethernet] <-->|Local API or MQTT| A[Integration adapters]
  M <--> A
  A <--> CORE[CPsmart Core: state, device registry, permissions, automation]
  CORE <--> DB[(SQLite)]
  CORE <-->|Authenticated HTTP and WebSocket| UI[Wall panel / phone / installer UI]
```
For Ethernet coordinators, Pi and coordinator need mutually reachable local network addresses; they need not be physically adjacent. Prefer Ethernet links, DHCP reservations, and documented network segmentation. USB radio is a direct local connection, not a LAN device. Zigbee routers and endpoints do not require IP addresses.

## 3. Proposed repository layout
```text
apps/core/           Local backend and service orchestration
apps/panel/          Shared installer and customer web UI
packages/contracts/  Typed public API, capabilities, DTOs and event schemas
packages/integrations/  Adapter interfaces and implementations
packages/test-kit/   Isolated simulated hardware and integration fixtures
deploy/pi/           Provisioning, systemd templates, kiosk and recovery
docs/                Product specs, acceptance evidence and device catalog
```
Start minimal; create folders when needed and adapt to the actual toolchain. Do not make a separate microservice for every adapter unless justified. The process boundary around Zigbee2MQTT/Mosquitto is deliberate. Keep domain logic independent of transports.

## 4. Domain model
Proposed logical entities (not yet a database migration):
- Home: ID, label, timezone, installation status.
- Floor: home ID, label/order; Room: floor ID, label/order.
- IntegrationInstance: ID, provider type, enabled/health state, non-sensitive connection config, secret reference. Permit multiple instances where supported; one active coordinator per Zigbee network and single-network initial scope.
- Device: stable internal ID; integration ID + stable provider identifier unique; model/manufacturer/firmware, discovery and last seen; device class, eligibility and health. Never use mutable IP or friendly label as identity.
- Channel/endpoint: unique within device (provider endpoint/index); human name, room assignment, capabilities, enabled/assigned flags. One physical switch may expose multiple independent channels in different rooms.
- Capability: typed operations (initially switch on/off; later brightness, power measurement, sensor values, cover positioning). Do not expose unsupported actions. Router/repeater is infrastructure, not a light.
- State: observed values + timestamp/source/quality, availability (unknown/online/offline/stale), pending command correlation.
- SetupProgress: current step, saved input, integration status, explicit completion marker, recoverable validation errors.
- User/Role/Session: local authentication and authorization; separate installer and customer; optional scoped support access later.
- Scene/Automation/Schedule (later): target channel IDs, conditions, actions, timezone and enabled state, audit history.
- Command/Audit records: correlation, result, timestamps and redacted diagnostic detail; retention policy.

Persist identities/assignments transactionally. Re-discovery updates existing records without duplicates; renamed devices and DHCP changes preserve assignments. Store secrets separately with restricted permissions and exclude them from ordinary config exports/logs. Keep database and provider data (including Zigbee network state) backed up consistently; never intentionally generate a replacement Zigbee network on normal startup.

## 5. Adapter contract
All adapters expose common operations, with feature flags for capabilities:
- configure/validate settings, start/stop, health/check connection
- discover/list supported devices; begin/end commissioning if available
- normalize discovery, availability and reported state/events
- identify a physical endpoint using an explicit report or supported identify operation
- execute typed commands and report transport errors, timeouts and confirmed outcomes
- reconcile state after startup/reconnection without sending old commands
- remove/unpair only via explicit authorized workflow; diagnostics and backup hooks as appropriate

Use stable provider data (Zigbee IEEE address + endpoint, Tasmota stable device ID/topic mapping, Shelly stable device identity). Check state and capabilities against the model/firmware. Unknown devices are discoverable candidates but not automatically controllable. Normalize incoming data and validate schemas. Do not execute shell strings from UI input.

## 6. API and event semantics
Proposed resource groups: /api/setup, /api/integrations, /api/homes, /api/floors, /api/rooms, /api/devices, /api/channels, /api/commands, /api/health, /api/scenes and /api/automations. Define request/response types before implementing. Installer-only mutations and diagnostics require role enforcement server-side.

A command is pending until device-reported state confirms it (or the adapter returns a reliable device-response result); accepted transport is not confirmation of physical actuation. Timeouts become failed/unknown, never false green success. Do not resend delayed stale commands automatically. UI shows confirmed state, pending action, last report and offline/stale status. Prefer explicit ON/OFF over toggle. Handle races with physical switch changes; never overwrite newer reports with stale data. Reconnect clients with snapshot then sequenced events or equivalent no-gap reconciliation.

No MQTT publish directly from browser; backend validates actions and authorization. API must restrict access to the local installation and authorized roles. Wall and mobile should reconcile to the same actual state.

## 7. Runtime, recovery and security
- Pi boots supervised services; dependencies and readiness checked before dashboard. Kiosk starts after backend ready, with recovery status rather than blank screen. Use bounded restart/backoff and clear health diagnostics.
- Internet loss != LAN loss. Wi-Fi devices require Wi-Fi; Ethernet Zigbee remains available if Pi, coordinator and LAN paths work. A USB coordinator removes this LAN dependency between Pi and radio but not mobile access dependency. If hub or coordinator fails, central control of affected devices stops; approved physical switches should still control their own loads.
- Identify stale state after broker/device reconnect, reconcile from actual reports/queries, and never replay old actuator commands. Temporary joining closes after timeout, wizard finish, cancellation or restart.
- Unique credentials per installation, least-privilege broker ACLs, isolated services, restricted filesystem, no anonymous broker, no public port forwarding. Bind/restrict local interfaces appropriately; encrypted transport where supported and securely provisioned. Address device LAN risks and document any protocol limitations.
- Role checks, session expiry, first-run ownership/installer authorization, credential rotation and auditable privileged actions. Do not ship a shared default administrator password.
- Backup SQLite plus adapter configuration/network state and secrets in protected backups with integrity checks. Restore to tested supported hardware; do not form duplicate networks. Updates are versioned, compatibility-tested, recoverable and require an appropriate deployment gate.
- Use time-zone aware schedules; define behavior after missed events and reboot; no surprise activation. Restrict ongoing automation scope to approved device classes.
- Log health, commands, setup transitions and failures with redaction, bounded retention and no household secret data in GitHub.

## 8. Testing
Use tests for domain rules, adapters against fixtures, schema validation, authorization, idempotency, reconnect/timeout propagation and UI flows. Run build, lint, typecheck and automated tests in CI. Separate hardware acceptance records by actual SKU, firmware, adapter version, date, topology and outcome. Test offline internet, router reboot, Pi reboot, coordinator disconnect, repeater outage, manual switch and multi-channel sync. Record limitations. Mock results cannot mark real-hardware acceptance complete.
