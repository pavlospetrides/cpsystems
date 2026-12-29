# CPsmart — UI/UX implementation reference

Status: proposed design reference for founder review; use this together with the agreed product and architecture requirements. This describes the desired UI, not implemented application functionality.

Open [cpsmart-ui-prototype.html](cpsmart-ui-prototype.html) in a browser (download raw from GitHub if needed). The self-contained HTML includes 18 inspectable screens, Wall panel / Mobile app preview, light/dark appearance and simulated navigation, toggles, pairing, channel identification and scenarios. No external servers, credentials or hardware are accessed. Example outcomes and addresses are NOT production data. The preview selector and device-mode buttons are design-review tools; do not ship them in the customer product. The phone bezel and status bar are also preview-only; use actual OS safe areas/status bar for mobile.

## Design direction

Premium, phone-like touch experience; original CPsmart product identity, restrained and calm rather than a copy of an existing proprietary interface. Do not design an ordinary admin dashboard or web form pasted onto a tablet.

- Warm porcelain background, graphite ink, deep forest accent, restrained warm amber for active lighting and warnings. Dark mode is true graphite, with a matching surface for every component; no bright white card containers.
- Use substantial rounded tiles, subtle borders/shadows, consistent 8px spacing rhythm, concise headings and clear icons. One emphasis per view. Do not use decorative labels, gradients everywhere or gratuitous numbers. Avoid tiny controls.
- Design tokens from prototype: light background #F4F4F0, card #FFFFFF, text #202622, muted #747A75, border #E4E6DF, brand #25493B, selected tint #E1ECE5; dark background #141716, surface #202522, text #F6F7F1, muted #AAB1A9, border #333A34, brand #AFD3BD, selected tint #303E34. Amber warm state #F3E7D0 / #453C29; accessibility contrast must be verified before release.
- Font: modern platform sans-serif, e.g. system font. Use 32–39px major heading, 17–20px section, 14–16px standard text, 12–13px secondary, responsive. Never reduce essential text just to cram screens. Use 44–48px minimum touch targets, visible focus, accessible labels, explicit pressed/selected/status, no color-only state. Names must wrap safely.
- Card radius 16–22px, main action radius 12–14px, navigation control radius 16–20px. Fluid padding 16–28px, gaps 8–16px. Use consistent line icons.
- Use subtle 150–250ms transitions for toggles, routing and state changes; respect reduced motion. Do not play endless decorative animations.
- English copy in prototype is illustrative. Implement Greek/English localization keys, with real translations and long-string layout tests. No hardcoded customer names, devices, clocks, addresses or state.
- Brand mark: use the founder-supplied CPU Clinic robot symbol only, cleaned from the supplied image ([cpuclinic-robot.png](assets/cpuclinic-robot.png)). No blue circle, enclosing rectangle, white badge or CPUCLINIC lettering. The small monochrome robot sits beside the CPsmart wordmark in the shared header, on both wall panel and phone; approximately 25×30px at standard layout, with transparent background and theme-aware foreground (graphite in light mode, pale gray in dark mode). The cleaned image is a derived logo asset for founder review; preserve the recognizable robot silhouette and do not redesign it or add vendor badges. Keep the product wordmark CPsmart separately readable.

## Target platforms

| Surface | Presentation | Navigation |
|---|---|---|
| 7-inch wall panel | Landscape, touch-first, kiosk fullscreen. Fit actual display resolution/orientation during hardware acceptance. At wide widths use 2–4 card columns and concise top bar. | Customer: persistent compact left rail (Home, Rooms, Devices, Scenes, Settings). Installer: step progress and bottom Back/Continue; no consumer navigation until authorized completion. |
| Mobile phone | Portrait, safe-area-aware, natural vertical scrolling, 2-column device/room tiles, 3 scene shortcuts where space allows, full-width forms. | Floating rounded bottom navigation (Home, Rooms, Devices, Scenes, Settings); customer pages within same home/backend. Android/iOS status/system navigation belongs to OS or responsive browser. |
| Narrow/responsive | Stack cards or reduce column count and keep text/touch controls readable. | Responsive equivalent; no horizontal clipping. |

Mobile is a dedicated layout, not a shrunken landscape dashboard. Initial implementation remains a responsive local PWA as previously planned; separate native iOS/Android implementation is not implied by this design. Remote access is a later separately secured feature. Mobile onboarding of the app to a home must be authorized; never infer unrestricted access merely because phone is on Wi-Fi. On initial release, installer workflow is primarily designed for wall panel, but authorized responsive installer access can reuse the same screens.

## Screen specification

The reference has 18 views. The selectable initial integration cards are Zigbee, Tasmota and Shelly only. The installer uses a linear flow with conditional integration screens. A technician can revisit appropriate maintenance screens after setup. "Demo ready" statuses in the HTML MUST be replaced by real health and state in production. Read INSTALLER_WIZARD.md for every required gate, state and edge case.

| View | Elements, visual hierarchy and interaction |
|---|---|
| 01 Welcome & Network | CPsmart wordmark, title, language picker, local Ethernet/Wi-Fi status, assisted network setup, secure installer authorization. Continue only on validated readiness. |
| 02 Select Technologies | Multi-select cards in a two-column grid: exactly Zigbee, Tasmota and Shelly (once available). Icon, name, short transport label, selection check. Omit deferred integrations; no generic Wi-Fi compatibility. |
| 03 Zigbee Coordinator | Ethernet/PoE and USB choice cards, conditional IP/hostname, port, adapter/model or serial-device fields, Test Connection. Show clear pending, connected, rejected, timeout and retry states. Do not assume a universal port. |
| 04 Zigbee Repeaters | Router list with name/location/type/availability; Add Repeater, timed joining/pairing progress, confirmed router vs unsupported device. Empty state, skip option, optional multiple repeaters, confirmation before removal. |
| 05 Network Verification | Coordinator, broker/driver, repeaters and join-closed status list. Show provisional coverage warning, diagnostics and real errors. No false signal score. |
| 06 Tasmota / Shelly | Card/row for each selected supported integration, relevant settings and health/verification. Tasmota broker configuration and Shelly API access. If no other technology selected skip automatically. Real production fields depend on verified adapter. |
| 07 Create Home | Name, floor list/selector, room cards, add/edit/delete controls with validation. Later assign repeater provisional locations to rooms; stable identifiers. |
| 08 Discover & Pair | Integration filter, single/batch pairing cards, discover/enroll button, per-device interview/availability/capability result, cancel/timeout/close joining. For Wi-Fi give applicable provisioning instructions; no generic pairing guarantee. |
| 09 Identify & Assign | Physical switch illustration with 1..N real endpoints, active channel from actual reported event, channel name and floor/room select, save each channel and show assignment progress. Alternative identification when physical press unavailable. |
| 10 Test & Finish | Validation checklist, actual integration/endpoint tests, offline/manual control checks, backup status and review warnings. Finish only on real required acceptance; do not mark simulation results successful. |
| 11 Home | Header/household label, real active lighting count, all-off action explicitly scoped to approved lights, quick scene cards, favorite device tile grid. Every tile represents capability, actual status and pending/error/offline separately. Phone layout prioritizes top summary, scenes then favorites; panel shows more cards comfortably. |
| 12 Rooms | Floor picker, room cards showing name, icon and actual device counts. Tap opens selected room; no fake room counts. Mobile two columns; panel use broader grid. |
| 13 Room Detail | Room name, back/navigation, assigned actual devices, controls per capability. Mobile scrollable tiles; panel larger touch controls. Show unavailable devices similarly to all-devices view. |
| 14 All Devices | Normalized device/channel grid or list across integrations, actual states, offline/unknown/pending with last seen where known. Customer sees friendly names, not protocol/credentials. |
| 15 Scenes | Home/Away/Movie/Sleep as configurable examples, selectable scene tiles, create/edit authorized user scenes, link to automations. Scene execution uses real command feedback and partial-failure display. |
| 16 Automations | List of user-created schedules/rules, status, edit/enable/disable/add. Production editor: trigger, time/condition, target capability, action and confirmation. No unsafe default actions; define missed-event policy. |
| 17 Customer Settings | Appearance/system theme, language, local connection/house name, account and authorized installer entry; no secrets or unprivileged technician actions. |
| 18 Technician Maintenance | Protected route: manage integrations, add repeaters, add devices, rooms/assignments, health, backup/recovery. Requires installer permission. Never reset working network merely to revisit setup. |

## Additional state designs required in implementation

The prototype illustrates the happy path and selected warnings; the agent must implement loading/skeleton, first-run empty, validation error, local network unavailable, pairing timeout/cancel, unknown device, unsupported model, device pending, actual command failed, disconnected/stale state and permission denied. Do not treat prototype buttons as the real implementation. Disable or label unavailable operations. Add accessible dialogs for authorization, Wi-Fi credentials, model-specific setup, confirmation of unpair/delete and new/edit automation. No destructive action without explicit confirmation.

## Component and backend rules

- Shared design system components: Button, IconButton, SelectableTile, DeviceTile, SceneTile, RoomTile, StatusLabel, FormField, FloorSelector, StepProgress, WizardFooter, NavigationRail, MobileTabBar, Sheet/Dialog, Toast/InlineError. Maintain one token source and one normalized capability model on both platforms.
- Backend supplies real connected/available/last-seen, provider identity, capability and state. No hardcoded model count or UI-driven mock success. No direct MQTT from browser. Keep product data distinct from UI presentation.
- In an actuator tile, show reported state and accessible on/off label; pending feedback after authorized command; failure/timeout leaves state unknown/previously confirmed with warning. A disconnected device is disabled or clearly marked and does not receive delayed replay. Physical switch state updates both UIs.
- Role checks server-side. Installer authorization is required before entering protected settings; setup preview bypass is not production behavior.
- Keep shared local backend and PWA direction from ARCHITECTURE.md. UI source is reference only, not a framework scaffold or production implementation.

## Design review and acceptance

- Inspect every screen in actual wall panel resolution and representative 360–430px phones, in light and dark themes and Greek/English. Verify no horizontal clipping; ensure navigation remains easy to reach.
- Test touch, keyboard/accessibility, reduced motion and visibility of pending/offline/error states. Ensure display doesn't cause unintended activation when waking.
- Ensure selected technology changes actual wizard path and only shows supported options. Confirm repeaters occur before end-device pairing.
- Demonstrate same real switch state from physical press, wall panel and phone. No fake production connection or discovery.
- Validate on the actual Pi display and at least one actual phone. Record screenshots/results and known deviations. Founder must approve final colors, typography, logo and layout before claiming final design.

## Delivery order
Follow ROADMAP.md, not the order of mockup screens. Phase 0 uses this style for basic screens; Phase 1–3 add working functionality before final polish. Phase 4 implements full guided commissioning; Phase 5 delivers customer wall-panel and mobile layout. Future features require their own acceptance gates.
