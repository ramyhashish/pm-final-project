# Driver alert notification., Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** A three-year delivery driver who completes dozens of stops a day, often in bad weather with his hands full (UXR-01).

## 1. The Big Picture
- **Vision:** To elemitate the delay caused by route changes by having "Driver alert notifications."
- **Press release:** RouteLogic Velocity: Route Changes Now Reach Drivers the Moment They Happen
Driver Alert Notifications end the wait between a dispatcher's decision and the driver's next turn
- **Success metric:** Route-change time-to-driver: the median time from a dispatcher's reassignment to the driver opening the updated route. Why this one: It measures the moment of misery directly. Today the lag is 8-15 minutes (BUG-2044), and the PRD target is under 60 seconds for delivery. It moves within days, so it can show a result in a 4-week, 3-account pilot. Baseline: Capture it in week 0 from existing logs. The 8-15 minute figure comes from a bug report, not a measured baseline. Pass line (proposal): median under 2 minutes to open, with 90% of alerts delivered under 60 seconds. Opening depends on Diego's hands being free, so don't put the full pass or fail on the open time. Report the delivered time separately. Delivery latency is the part the feature controls, and open time is the part the driver controls.
- **Guardrail:** Live Dispatch Board adoption by drivers and coordinators: Baseline from is 88% for drivers and 91% for coordinators. Flag any drop of more than 3 points, which is my proposed threshold. A drop would suggest the alert is replacing the board or adding clutter.

## 2. The Details
### User stories
- As a driver, I want to be instantaneously notified with any route change, so that I would take the the most efficient route to avoid delivery delays.
### Screens to build
- Screen1: Lock screen push alert.
- Screen2: View shows the old and the new route clearly visually separated.
- Screen3: Success / Confirmation (On the New Route)
### Functional requirements
- Trigger on route change. The system sends a push alert to each affected driver when a dispatcher reassigns or changes their route.
- Delivery latency. The alert reaches the driver's device quickly after the dispatcher saves the change.
- One-tap open to the current route. Tapping the alert opens the updated route directly.
- Minimal alert text. The alert says the route changed and nothing more is required to act on it.
- High-priority sound or vibration by default. The alert is noticeable in a truck cab or at a doorstep.
### Smart behaviors (Situation → Outcome)
- If a dispatcher saves a route change → the system sends one alert to each affected driver.
- If the same driver gets several changes within seconds → each change is logged, and the alert opens whichever route is current at tap time. (Grouping alerts is a Could Have.)
- If the driver taps the alert → the app opens directly on the updated route, with no menus in between.
- If the app is already open when a change arrives → an in-app banner replaces the lock-screen alert, and the route refreshes in place.
- If the driver is on the old route screen when the change arrives → the screen refreshes and shows "Route updated" with the time of the change.
- If the driver's phone is silent or on Do Not Disturb → the alert still vibrates and shows on the lock screen, subject to OS-level limits.
### Technical constraints
- No database or persistence. No localStorage, IndexedDB or file storage. State resets on reload, which is fine for a test session.
- No backend or APIs. No network calls, no auth, no server routes. Fake data lives in one local object.
- No real route logic. No maps, geolocation, optimization or ETA calculation. The stop lists (old and new) are hard-coded.

## 3. The Logistics
### Features out
- Alerts for coordinators, dispatchers or managers. The persona is the driver.
- SMS, WhatsApp or email fallback. It formalizes the off-platform behavior you're trying to remove.
### Edge cases & safety guard
- Device is offline when the change is sent, Never Show a late alert as if it were current, or count it as delivered in the metrics.
- Notifications are disabled at OS level, or the push service fails, Never Fail silently, or count the driver as reached. This is the same silent-failure pattern as BUG-2061.
### Decision log
- Decision 1: Alert drivers about route changes only
- Context: The original B6 description covered route changes and compliance flags. The team is 2 engineers and 1 designer, and the pilot runs 4 weeks across 3 accounts.
- Options considered:
- (a) Route changes and compliance flags, as originally described.
- (b) Route changes only, to drivers only.
- Decision: Option (b). The alert has one trigger, one recipient type and one job.
- Why: Route-change lag (BUG-2044) is the moment of misery, and compliance flags target the coordinator workflow, which belongs to B1. A single alert type also keeps the primary metric clean: time from route change to the driver opening the route.
- Trade-off accepted: Compliance-related alerts are not delivered in the pilot, and coordinators and dispatchers get no alerts. The Live Dispatch Board remains their view.
- Revisit when: B1 ships, or pilot data shows dispatchers need delivery confirmation.
### Evals
- Trigger accuracy: At least 99% of route changes produce exactly one alert per affected driver, and 0 alerts go to unaffected drivers.
- Route freshness on open:At least 99% of alert opens show a route that matches server state at open time.
- Delivery rate: At least 95% of sent alerts are delivered.

## MoSCoW scope
- **Must:** Push fires when a dispatcher reassigns or changes a route. This is the missing trigger behind BUG-2044, with no other event types.; Alert reaches the driver within a set latency target (proposal: under 60 seconds, replacing the 8–15 minute lag). The target is the pilot's pass or fail. An alert that arrives late is the original problem with a new icon.; Alert text says a route changed and one tap opens the updated route. Diego has a package in hand in the rain, so he should need no menus. Detail on what changed is not required.; High-priority sound or vibration by default. A silent alert is missed in a truck cab or at a doorstep. No settings screen is needed.; Event logging: sent, delivered, opened, with timestamps. Without this, a 4-week, 3-account pilot cannot show an effect. It's the only must-have that serves measurement rather than the persona.
- **Should:** Summary of the change in the alert (stop added, removed or reordered, plus the next stop). It saves an app open, but Diego can succeed without it.; Delivery and opened indicator for the dispatcher (small, on the existing board). This is the best route to replacing WhatsApp confirmation. Keep it minimal to protect the Live Dispatch Board guardrail.; Queue and deliver on reconnect, with a "sent earlier" timestamp. Rural drivers like Priti lose signal (BUG-2050), and a late alert should show that it's late.; One-time in-app banner if notifications are disabled at OS level. In a 3-account pilot, the CS lead can check this by hand, so it's a Should only if time remains.
- **Could:** Acknowledge from the lock screen ("Got it"), which gives dispatchers confirmation without a call.; Grouping rapid successive changes into one alert. Pilot telemetry will show whether alert fatigue is real.; Re-alert if unopened after a set time.; Alert performance view for CS and product (delivery rate, time-to-open).
- **Won't (now):** Compliance-flag alerts. This was in the original B6 description. It targets coordinator workflow, adds noise for drivers, and dilutes the pilot.; Alerts for coordinators, dispatchers or managers. The persona is the driver.; Notification preferences, channels or quiet hours. Defaults only.; SMS, WhatsApp or email fallback. It formalizes the off-platform behavior you're trying to remove.; Chat, action tracker or two-way messaging. That's the wider initiative concept, not this feature.; One-tap Mark Delivered or Start Route changes. Diego's core friction (BUG-2055, BUG-2079) still isn't covered by B6 and needs its own feature.; Fixes to the dispatcher-side status lag (BUG-2072) or GPS drift (BUG-2085).; AI-prioritized or predictive alerts. AI features score 2.1–2.4 CSAT.; Device or OS coverage beyond the pilot accounts' actual fleets. Confirm the device mix first, since BUG-2031 is specific to Android 12/13.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
