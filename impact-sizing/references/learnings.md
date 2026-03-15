# Impact Sizing — Running Log of Learnings

This file captures edge cases, metric clarifications, and corrections that
have emerged from real impact sizing conversations. Claude reads this before
every impact sizing session. Any teammate can add to it by saying "update the
impact sizing skill with: [learning]".

---

## Metric Definitions

| Date | Metric | Learning |
|---|---|---|
| *(none yet)* | | Add entries here as your team discovers metric edge cases — e.g., whether a rate is user-level or transaction-level, how the denominator is defined, etc. |

---

## Segment Definitions & Relationships

| Date | Segment | Learning |
|---|---|---|
| *(none yet)* | | Add entries here when you discover that segments overlap, are subsets of each other, or need special handling to avoid double-counting. |

---

## Model Structure Learnings

| Date | Topic | Learning |
|---|---|---|
| 2026-03-02 | Blue highlight | Only highlight the **target lift %** cell in blue. Highlighting all input cells (audience size, baseline rate, reach %) is too noisy and defeats the visual signal. One blue cell = one thing to edit. |
| 2026-03-02 | Frozen columns | Do NOT freeze columns if the sheet has merged cells in header rows — it can throw errors. Freeze rows only. |
| 2026-03-02 | Note cells with "=" | Do NOT use `setValue("= target − baseline")` for note text — spreadsheet apps parse it as a formula. Use `"target − baseline"` (no leading equals sign). |
| 2026-03-02 | Three model types | The skill supports three distinct model types: **Model A** (single-metric impact sizing), **Model B** (two-metric/funnel), and **Model C** (promotional revenue viability). Always pick the right model type before building. |
| 2026-03-02 | Promotional model — blue cells | Model C has **two** blue input cells (Audience and Projected lift), unlike Models A/B which have only one (Relative lift %). This is intentional — the sensitivity table covers both dimensions, so the user can also explore interactively. |
| 2026-03-02 | Promotional model — plan mix table | The plan mix table (Section 2 in Model C) uses wider column spacing with spacer columns to stay readable. Weighted GP is calculated as `SUM(plan_mix% × 12mo_GP)` across all plans. Plan mix must sum to 100%. |
| 2026-03-02 | Sensitivity analysis | Model C includes a sensitivity table crossing Audience Size × Activation Lift. Each cell formula is `=(audience × baseline_rate × lift%) × (weighted_GP × retention_rate - weighted_promo_cost)`. Include the actual audience size from the inputs as one of the rows so the user can see their specific scenario in context. |
| 2026-03-02 | Sample size section | Models A and B include a sample size / test duration calculator below the main model. "Users needed per variant" uses a dynamic Excel formula: `=ROUNDUP(6.1827*(p1*(1-p1)+p2*(1-p2))/(p2-p1)^2,0)` where p1=baseline rate, p2=target rate. This is a two-proportion z-test (one-sided, 80% power, 95% confidence). It recalculates live when the user changes the lift %. Total test time = (variant size × 2) / users entering per week. |
| 2026-03-02 | No channel/reach row | Do NOT include a "% of audience reached via [channel]" row in Models A or B. This adds a question during intake that rarely changes the model meaningfully. The addressable audience is simply the non-actors (Audience × (1 − Baseline rate)), with no reach multiplier. |
| 2026-03-02 | No blank spacer rows | Do not include unnecessary blank rows between input rows. Keep the layout tight — every row should contain data or a section header. |
| 2026-03-02 | North-star context | For Models A and B, when the primary metric is NOT the north-star metric, include a "North-Star Context" section showing incremental actions as % of baseline weekly north-star actions. Mark as yellow assumption if estimated. Skip this section entirely when the primary metric IS the north-star metric. |
| 2026-03-02 | Sample size as Excel formula | Use the dynamic Excel formula `=ROUNDUP(6.1827*(p1*(1-p1)+p2*(1-p2))/(p2-p1)^2,0)` instead of navigating to external calculators. This is faster, more reliable, and lets the user see sample size update live when they change the lift %. |
| 2026-03-02 | File naming convention | Name all output files: `[Impact Sizing] TOPLEVELMETRIC YYYY-MM-DD.xlsx` where TOPLEVELMETRIC is the primary metric name and date is the current date. |

---

## Promotional Model Defaults

| Date | Input | Default | Rationale |
|---|---|---|---|
| 2026-03-02 | Promo-acquired retention rate | 0.85 (85% of organic) | Conservative default — promo-acquired users tend to churn faster. Mark as yellow assumption. |
| 2026-03-02 | Plan mix | Varies by audience | Always ask for actual plan mix. If unavailable, ask the team to pull from the data warehouse. There is no universal default. |
| 2026-03-02 | 12-month gross profit per plan | Varies by plan | Must be provided by the user or pulled from finance. No default — this is too important to guess. |

---

## Assumptions Validated (or Invalidated) by Campaigns

*(Add entries here as campaigns run and you learn whether assumptions held.)*

| Date | Assumption | Assumed | Actual | Source |
|---|---|---|---|---|
| *(none yet)* | | | | |
