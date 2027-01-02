# 📊 Budget behavior and regression cases

Use this reference when changing the menu, history, diagnostics or reset logic. All amounts are percentage points of the weekly quota. A displayed 14% means 14 points of that quota. Keep the five-hour window independent.

## 🧮 Daily allocation

[DailyHistory and WeeklyOutlook](../SwiftCodexLimits/App/DailyBudget.swift) use the latest weekly reading and local calendar boundaries. The preferred daily budget is an integer from 1 through 100. Only the user changes that setting.

| Input | Meaning |
| --- | --- |
| R | Weekly balance now, equal to 100 minus weekly usage |
| S | Spending since local midnight or the latest full refill today |
| P | Preferred daily budget |
| F | Full days after today plus the last day's fraction up to the weekly reset |

1. Reconstruct the opening pool once with `R + S`. Earlier spending is already reflected in R. Never subtract yesterday's overrun again.
2. Today's plan is `min(P, (R + S) / (1 + F))`. Today gets one share even when a refill occurs during the day. A reset at midnight adds no extra day. Use the actual length of the last local day for its fraction.
3. Available today is the unspent share, bounded by R. After reaching P, a positive `R − P × F` is usable reserve. Once the reserve is gone, show **Pause today** and the signed difference from today's plan. An exact match shows 0%.
4. Split the balance after today's allocation across future days, up to P per day. Keep any surplus in reserve. Round cumulative allocations before differencing adjacent rows so rounded days add up to the allocated balance.
5. A missing, expired or implausible weekly deadline disables weekly projections. Keep the preferred plan when daily readings are usable.

## 🌙 Midnight example

| Moment | Expected result |
| --- | --- |
| 30 points spent before a 03:38 refill | Retain 30 in gray. Start the active budget and pace again. |
| 17 points spent after the refill | Daily history totals 47. The active plan was 13.98. Show 13.98 green and −3.02 red in both daily history and the forecast. |
| Next midnight with 83 left and a reset six days later at 03:38 | Today's usage is 0. Divide 83 by about 6.152 shares to get 13.49. The reduction from 14 is 0.51. |
| Another point spent today | 12.49 available. The plan remains 13.49 because R drops by one while S rises by one. |
| 3 spent by 01:14 | The dashed line allows 0.69 so far. Show 10.49% (−2.3%) in the menu bar and −0.51% beside the preferred 14%. |
| Stop now at the opening balance of 83 | The hypothetical rate is 83 divided by about 5.152 future shares, or 16.11 per full day. The +2.11 difference belongs only in the preview. |
| Change P to 13 | The reduction disappears. Archived amounts, plans and splits stay unchanged. |

## 🎛️ What each number means

- **Daily reduction** compares today's plan, rounded to hundredths, with P. Show it beside **Preferred daily budget** in Budget details. Yellow **Reduced by** takes precedence over a healthy pace. Faster spending retains the stronger warning. A reduction alone does not add a pace marker. When paused, the red overrun replaces the meter.
- **Menu bar** shows the available amount followed by the signed difference from the daily dashed line, rounded to tenths. A positive value means savings and a negative value means excess spending so far. With partial history the difference is an upper bound. Keep possible savings neutral. Omit the difference at rounded zero, on reserve, while paused and during global plans.
- **Saved so far** and **Spent above plan** compare spending with the dashed line while the daily allocation lasts and no completed cycle history is available. The line runs from midnight or refill to the earlier of midnight and reset. Local noon stays centered on 23- and 25-hour days. Never add savings to the available balance.
- At the daily limit the chart and paused menu bar show 0%. Above the limit they show the signed difference from the full daily allocation. Retain the dashed line for context and hide the pace marker. Usable reserve stays separate. For example, spending 16% against 13.7% at 14:29 shows −2.3% even though the dashed line is 7.7 points away. With no more usage the overrun stays at −2.3% until the next budget starts.
- After the first day closes or the daily allocation is used, the row under the chart compares all days since the latest confirmed refill. Carry the balance across midnight without crediting the new allowance as savings. Sum each completed day's archived plan minus usage in hundredths, plus today's actual overrun. Exclude earlier cycles and future allocations. For example, −2% yesterday and −5.3% today give **Over plan since reset** of −7.3%. A saved 6% offsets a 2% overrun to give **Saved since reset** of +4%. Never apply this total to the remaining pool again. With incomplete cycle data, keep the daily comparison until exhaustion, then show **Incomplete history**. A gap before a confirmed refill does not affect the later part of that day.
- **Current** uses the last hour of readings, with at least ten minutes of history. **Target** divides the available allocation by hours remaining. Early charges below one fifth of the plan get a grace period for pace warnings. Exhaustion takes priority.
- **Menu bar pace** centers the action above Current / Target in a 59 pt section that grows for wide numbers. The action and current rate share a color. The slash and target use the standard text color. For example, with 68 points left and about 18.4 hours to go in a global plan, show red **↑ Speed up** above **0.00 / 3.70**, with only 0.00 in red on the second line. When measuring, show a gray ellipsis for Current. Keep the ≤ bound on a partial target.
- **What if I use more today?** simulates additional spending without changing history. **Stop now** divides R by F when at least one full day remains. With less time left, show the allocation up to the actual reset. Keep this forecast separate from today's reduction.

## 📈 Forecast until reset

**Budget details** uses the existing `CodexLimits.budgetDetailsExpanded` preference, open by default. Show a 290 pt panel to the right of the 306 pt summary. Both columns share up to 600 pt of height, including the disclosure button on the left. Match plot boundaries and time and date rows across the columns. Line up the spending difference with the depletion forecast, target pace with current pace, and usage history with the daily plan.

**What if I use more today?** opens below the columns, above the native reset commands. Start collapsed. Store only the disclosure state in `CodexLimits.budgetPreviewExpanded`, independently of Budget details. In wide menus place the slider beside its results. In narrow menus stack them. Hide this control during global plans, when the weekly balance is empty or unknown, or when there is no future allocation. Reserve room for the footer, system commands and extra reset rows before sizing the charts. Allow scrolling inside the details panel if needed. Recreate the native menu after a toggle because AppKit retains its previous maximum width.

Use [BudgetForecast](../SwiftCodexLimits/App/BudgetForecast.swift) only with a valid weekly window in daily mode. Start both projections at R. Spend `max(0, P - S)` evenly over today's remaining interval for the preferred path, then P times each future day's weight. Interpolate within the first interval that reaches zero. The adjusted path uses today's allocation followed by the unrounded future rate. Do not project from the last hour's pace or deduct previous overspending again.

With 83 left at midnight, P of 14 and a reset six days later at 03:38:38, the preferred path runs out around 22:17 the night before. The shortfall is 3.13 points. The adjusted plan assigns approximately 13.49 per full day and 2.05 for the last 3 hours, 38 minutes and 38 seconds. When a shortfall is forecast, align the date and local time of **Plan ends** directly above **Runs out**, keeping both charts and pace rows aligned. The shortfall is a projection at the preferred daily rate, separate from the historical balance. A surplus stays separate. Global plans keep their own deadline and pace.

### 📆 Daily spending since reset

The blue **Used** labels above the weekly chart and **Daily plan** share one set of daily observations. The blue line tracks the remaining weekly balance. Each dot marks the start of a recorded day. All rows use one aligned meter and a right-aligned value.

- Use the archived plan for each completed day. Show the plan with a positive green balance for savings or a negative red balance for overspending. Omit a zero difference. For incomplete usage, show a lower bound on consumption and only report confirmed overruns as upper bounds on the balance. Fill the meter proportionally below the limit. The two segments divide the full bar in proportion to the total spent. Keep a visible red tip for very small overruns.
- Keep today's remaining allocation or usable reserve visible. When the plan is exceeded and there is no reserve available, show the same split as a completed day. Future rows retain their planned allocations. Past usage is already reflected in the balance.
- A cycle can cover eight local dates. Keep the seven calendar columns on the left and read the extra date from the local archive on the right. A refill at 03:09 on 1 Jan separates 28% before reset from 16% after it. For a plan of 14%, show **14% (−2%)** in the first row. Another 13% on 2 Jan leaves 71%. At 16% spent on 2 Jan against a 13.7% plan, show **13.7% (−2.3%)**. The weekly balance is 68%.

Use the last actual refill whether scheduled, banked or full. A lower usage reading together with an advanced weekly deadline beyond clock drift catches an early refill even if the first poll already includes spending. At a midnight reset attribute that first charge to the new day. A reset announcement or credit count alone never starts a new cycle. Without a confirmed start, the weekly deadline can bound the date range but cannot supply missing amounts. Show **No data** for missing days and **≥** for lower bounds. Stop drawing the recorded line at a gap.

## 📅 Recording and recovery

- Store up to 50 hours of detailed samples and 30 local calendar days of totals on this Mac. Disabling tracking pauses collection. Clearing the account snapshot clears history. Skip out-of-order samples and windows outside the weekly duration tolerance.
- Close a day on the next reading. Attribute a timely exact-midnight increment once to the closing day. A changed reading across a gap longer than six minutes cannot reliably locate that change. Mark uncertain totals as lower bounds. Do not invent a zero for a missing day.
- A full refill or observed change of cycle restarts spending and pace. Reject late replies for retired deadlines, allowing clock drift. On reopening, replay recent samples and repair affected days. A timer or an announcement alone cannot establish a refill.
- Archive the plan with the day. Compare only the last cycle's usage with that plan. Before-reset usage stays gray, including earlier cycles on multiple-refill days. Unknown plans remain gray. Match is yellow. Excess is red above the green portion within plan. Preserve hundredths in the compact labels and tooltips. The [monthly grid](../SwiftCodexLimits/App/SettingsView.swift) uses the same split.

## 🌐 Alternative reset plan

[PublicResetMenu](../SwiftCodexLimits/App/PublicResetMenu.swift) selects an eligible announcement once per session. A manual opt-out lasts for that announcement in memory. The original opening pool and time axis can span midnight. An expired, removed or refilled plan returns to daily planning. Personal reset credits alone do not change the balance.

During a global plan, compare the recent pace with the target to use the remaining pool by the announced deadline. The original line measures past savings. Do not show a daily reduction, duplicate the weekly balance or replace calendar history with global spending.

Show only the 306 pt summary during an active global plan. Omit the **Budget details** button, right column and spending preview. For example, a 596 pt expanded budget returns to 596 pt when daily planning resumes. A collapsed budget returns to 306 pt with its button available. Keep both saved disclosure preferences across the switch. An announcement alone does not hide the controls.

## 🧪 Checks and change log

Run `bash Scripts/check-presentation.sh`. The [daily checks](../Tests/DailyBudgetChecks.swift) cover the midnight example, history reopening, partial data, stale replies, small excesses, reserve, settings changes, global planning and daylight saving boundaries. For an installed app, compare `--budget-diagnostics` timestamps and PID with the running process. When paused, compare `chartLabel` with `pausedBalance` and `dailyComparisonValue` with `cycleBalance`. Check `showsDeadlineComparison`, `nextReset` and `preferredRunsOut` together. The raw `planDelta` measures the dashed line only. Inspect `cycleDays` (daily usage and allocations), `dailyPlan`, `dailyReduction`, `caption`, `pausedBalance` and the per-day `plan`, `beforeReset`, `afterReset` and `overBudget` fields. The `overBudget` field remains an unsigned magnitude for bar lengths. Compare the signed `budgetDelta` with `balanceLabel` for completed days.

| Change | Behavior to preserve |
| --- | --- |
| 2 Jan 2027 | Show the signed balance since reset below the exhausted daily chart. Pair the reset deadline with the projected depletion time. |
| 2 Jan 2027 | Switch to the actual daily overrun at exhaustion. Cover unchanged usage later in the day, exact limits, reserve, partial data and small overruns. |
| 2 Jan 2027 | Use plan minus spending for signed differences. Preserve unsigned actual usage and distinguish the dashed line at the current time from the full daily plan. |
| 2 Jan 2027 | Restore the Daily plan rows and show the split between spending within budget and overruns using archived daily plans. |
| 2 Jan 2027 | Show daily charges since the latest refill in the forecast. Cover scheduled, early, repeated and midnight resets, gaps, relaunch and the eighth date. |
| 31 Dec 2026 | Put pace guidance above Current / Target. Check stable width, reading order and the separate colors of both rates in light and dark appearances. |
| 31 Dec 2026 | Hide both disclosures during a global plan. Check compact and tall menus, saved preferences and the effective details state in diagnostics. |
| 31 Dec 2026 | Match the signed menu bar difference to the daily chart. Test the 01:14 example, savings, partial readings and rounded zero. |
| 01b4434 | Align the charts, pace rows and schedules. Test both independent disclosures in wide and narrow menus, including short screens. |
| 860f7dc | Open the saved details panel on the right. Compare the preferred and adjusted paths and label the last partial day. |
| 58b4dda | Expose reduced plans after midnight, isolate Stop now and split historical overspending. |
| ba6989d | Show the signed overrun above Pause today, keeping usable reserve separate. |
| 8a35e25, 8cfd6fd | Separate a hypothetical future rate from savings against the dashed line. The 31 Dec change moves the forecast into the preview. |
| 1d939a2, 8d02aea | Compare Target and Current at displayed precision and keep global guidance independent of the original line. |
| 64fac87, a621842, f8c5164 | Reject stale weekly windows and keep announcement selection scoped to one session. |
