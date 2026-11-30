# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | Driver alert notification |
| Persona | A three-year delivery driver who completes dozens of stops a day, often in bad weather with his hands full. |
| Expected outcome | Faster awareness and action on route changes |
| Primary success metric | Median route-change-to-driver-open time |
| Baseline rate | Measure in Week 0; current observed lag is approximately 8–15 min but is not a validated baseline, <2 min median time-to-open; ≥90% delivered within 60 sec |
| Guardrail metric | Live Dispatch Board adoption |
| Guardrail boundary | Drivers 88%; Coordinators 91% |
| Second guardrail | · |
| Minimum Detectable Effect | 20% reduction in median route-change-to-driver-open time. |
| Sample size per arm | ~800 eligible route-change events total, ~400 per variant |
| Traffic split | 50% Control / 50% Treatment |
| Test duration | 4 weeks across 3 pilot accounts |
| Significance threshold | α = 0.05 (95% confidence) |

## Control vs. Variant
- **Control (A):** No Driver Alert Notification. When a dispatcher changes or reassigns a route, the driver does not receive the new lock-screen push alert and must discover the route change through the existing product experience.
- **Variant (B):** A lock-screen push alert is sent to the affected driver when a dispatcher changes or reassigns their route.
- **Held constant (isolation check):** Everything else remains unchanged: route logic, maps, geolocation, optimization, ETA calculation, dispatcher workflow, compliance alerts, coordinator/dispatcher/manager alerts, and SMS/WhatsApp/email communication are not changed as part of the experiment.

## Hypothesis
> I believe that Driver alert notification for A three-year delivery driver who completes dozens of stops a day, often in bad weather with his hands full. will result in Faster awareness and action on route changes, as measured by a 20% reduction in median route-change-to-driver-open time. change in Median route-change-to-driver-open time within 4 weeks across 3 pilot accounts. We will protect Live Dispatch Board adoption throughout the test.

## Shipping criteria
> We will **ship** if Median route-change-to-driver-open time improves by ≥ 20% reduction in median route-change-to-driver-open time. at α = 0.05 (95% confidence) and Live Dispatch Board adoption does not reach Drivers 88%; Coordinators 91% after 4 weeks across 3 pilot accounts.
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 4 weeks across 3 pilot accounts, no results reviewed before this date.
