# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | Driver alert notification |
| Goal | Awareness |
| Launch tier | S, Minimal |

## Goal & Audience
- **Goal:** Awareness, activate alerts for at least 85% of active drivers in launch accounts and cut median time-to-driver to under 2 minutes.
- **Target audience:** Primary audience: drivers (permission opt-in). Secondary: dispatchers (trust and usage). Email audience: customer ops leads, whose job is to get their drivers to enable notifications.

## Launch Tier
- **S, Minimal**, Very specific audience; the drivers, dispatchers, and very specific users.

## Channels
1. **Owned: In-app onboarding, a small tutorial video and demo that shows the driver how the new feature works.**
2. **Owned: Emailing our existing customers in the big cities that experience the most of the route changes about the major enhancement that would enhance their shipping experience..**
3. **Earned: _(not filled in)_**

## Enablement & Assets
Assets: 1-30–45 second tutorial video, captioned, no audio needed. 2- Interactive demo (reuse the prototype)
Enablement: Support: Troubleshooting FAQ and canned responses for: not receiving alerts, alert arrived late, alert opened an old route, notifications disabled, phone offline.

## Ownership, Budget & Timeline
- **Ownership & budget:** 1- In-app permission prompt and one-screen intro (build) -> Owner: Engineering lead -> Extra cost: Internal time, competes with pilot capacity
2- In-app intro design and tutorial storyboard -> Owner: Designer -> Cost: Internal time
3- 30–45 second tutorial video (captioned) -> Owner:Designer -> Cost: Possible: voice, music, editing tools, or an outside producer -> Gap: no video skills or tools confirmed
4- Email, help-center article, one-pager	-> Owner: Customer service managers. -> Cost: Internal time.
5- Support and Sales training -> Owner: PM unit.
6- Pause-the-launch decision -> Owner: PM unit.
- **Timeline:** Phase 1: Goal: prove the feature works and prepare launch assets with real data.
Weeks 1–2: Engineering ships the alert and logging. CS lead runs the rollout checklist with the three accounts and drafts the FAQ and talk track. Designer storyboards the tutorial and builds the intro screen design.
Weeks 3–4: Record the video. Draft the email, help-center article and one-pager. Capture baseline and pilot metrics. Support and Sales get a first briefing.
Phase2: Goal: release to all customers with clear, accurate messaging.
Week 5: Update claims with pilot results and counts. Final training for Support, Sales and CS. Select email cities using the route-change data.
Weeks 6–7: In-app onboarding goes live first, with the permission prompt, intro and tutorial video, so drivers are prepared before customers ask about it. Then the email goes to segmented city accounts, and the help-center article and FAQ publish.
Week 8: Daily monitoring of delivery rate, notifications-disabled rate, and crashes on alert open. Support escalations go straight to engineering.
Launch-day rule: don't send the email until the in-app flow is live and Support has the FAQ.
Phase 3: Post-launch (week 9 onward)
Goal: confirm the impact and decide what comes next.
Weeks 9–10: First post-launch review of the primary metric (time-to-driver), the guardrails and Support tickets. Send the pilot and early-GA one-pager to accounts.
Weeks 11–12: Review the revisit triggers in your decision log: delivery-rate gaps, alert fatigue, and dispatcher demand for a delivery indicator.
Ongoing: Monthly metrics report from CS. Feed findings into the next feature, with one-tap Mark Delivered as the main candidate.

## Success Metrics
- **Metrics:** 1- Time-to-driver (primary): median time from the dispatcher's change to the driver opening the updated route - Target: Median under 2 minutes to open, with 90% of alerts delivered within 60 seconds (today's lag is 8–15 minutes per BUG-2044, a bug-report figure, not a measured baseline)
2- Reach rate: share of drivers in launch accounts who can receive alerts (notifications enabled, app updated) and had at least one alert delivered. Target: At least 85% of active drivers reachable in launch accounts by week 8 after GA
3- Alert delivery rate: delivered divided by sent - Target: At least 95%
- **Bad signal to watch for:** A wrong-driver alert, or a stale route shown as updated. Either one is a launch-pausing failure, because it sends a driver the wrong way with a new icon.
- **Likely post-launch decision:** Double-Down
