# Decision Brief: Kirim Cepat's On-Time Delivery Drop
Last-mile delivery, 1 June to 30 August 2026

**Business context.** Kirim Cepat's on-time rate fell in one operating city last quarter. Management needs to know whether this is a real shift or weekly noise before deciding how to respond.

| # | Field | Entry |
|---|---|---|
| 1 | Decision owner | Head of Operations |
| 2 | Decision and options | Should we respond to the drop by: (A) switching courier partners, (B) adding fleet, or (C) waiting and monitoring weekly, since the drop may be normal variation? |
| 3 | Cadence and deadline | One-off decision, made within one week of receiving the analysis; weekly review afterwards |
| 4 | Question type | Analytics (where, when and with which courier partners the on-time rate fell) and inference (whether the drop exceeds weekly noise) |
| 5 | Unit and target | One row = one delivery order. Target = on-time rate (share of orders delivered by the promised time), per city per week |
| 6 | Variable map | On-time rate may depend on courier partner, city, distance, package type, week and order volume. Not in data: weather and courier partners' capacity |
| 7 | Metric | On-time rate = orders delivered at or before the promised time ÷ all orders, counting each order once (one row per order_id). Window: 1 June to 30 August 2026 |
| 8 | Naive baseline | The shortcut to beat: calling the drop real because the recent month (weeks 9–13) averages lower than before, ignoring weekly variation |
| 9 | Cost of error | **False alarm:** we act on normal variation, paying for more fleet or a new courier partner that was not needed, or straining a partner relationship with an unfair warning. **Miss:** we wait while the drop is real, so late deliveries continue, complaints may rise and some customers may eventually leave |
| 10 | Guardrails | Switching couriers or adding fleet must not cause the on-time rate in cities without a drop to fall below their normal weekly range |
| 11 | Feasibility and leakage | No order-creation time, so only delay against promise is measurable. `actual_time` is known only after delivery |
| 12 | Decision rule | **What counts as a real drop** in the recent month (weeks 9–13): at least one week far below the normal range (under the lower 3-sigma limit) with no one-off event to explain it, or at least 4 of 5 weeks clearly below the usual average (more than 1 sigma).<br><br>**Action:**<br>• Not real → wait and monitor<br>• Real, one or more couriers' on-time rates fell clearly more than the others' → warn and ask for the cause and a fix; switch if there is no clear fix, or if still below the normal range after 2 weeks<br>• Real, couriers' on-time rates fell by a similar amount → check capacity with operations; add fleet if short, otherwise wait and investigate |

**Definitions.** *On time:* delivered at or before the promised time. *No delivery scan:* counted as not confirmed on time; results are also shown without these orders. *Week:* Monday to Sunday, based on promised time. Week 1 starts on Monday 1 June 2026.

**Method.** A weekly control chart (p-chart) for each of the four cities. Weeks 1–8 set the normal range and weeks 9–13 are checked against it. If a city drops, the size of the drop and each courier's change in that city are reported in percentage points with a 95% CI. A courier fell "clearly more" when its CI lies entirely below the other couriers' CIs. Each courier's change in delivery time is also tested, in minutes.

**Limits.** A drop that began before week 9 is harder to detect. Differences between couriers may reflect changes in distance or package mix.