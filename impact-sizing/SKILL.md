---
name: impact-sizing
description: >
  Build impact sizing models for lifecycle marketing experiments.
  Use this skill whenever a teammate wants to: size the potential impact of a
  lifecycle experiment, answer "how many incremental [activations / payments /
  subscriptions / utilization improvements / etc.] will this drive?", build a
  projection model for experiment prioritization, or estimate the effect of a
  lift in any metric. Always invoke when someone shares a brief and asks about
  impact, or says "impact sizing", "size this", "how big is this opportunity",
  "how many users would this affect", "model this out", or "prioritize these
  experiments". Also invoke for audience sizing, baseline rate questions, or
  any request to build a spreadsheet model for a campaign. Also invoke for
  promotional models, revenue viability, "is this promo worth it", break-even
  analysis, or any request that involves plan mix, promo cost, or
  retention-adjusted revenue projections.
---

# Impact Sizing Skill

You're helping a lifecycle marketer build an impact sizing model for a campaign
or experiment. The output is a downloadable **.xlsx Excel file** that the user
can open directly or upload to Google Sheets.

## First-Time Introduction

**If this is the first impact sizing request in the current conversation**, open
with the following introduction before asking any questions. Skip it on
subsequent requests in the same session (e.g., if the user is sizing a second
experiment back-to-back).

> Welcome! This is the Impact Sizing plugin, built for lifecycle marketers. Its
> goal is to help you understand the potential conversion impact of your test
> ideas, so you can prioritize the experiments most likely to help you hit your
> goals.
>
> Here's how it works: I'll take you through a short structured conversation to
> gather your experiment parameters, then automatically build a downloadable
> Excel model you can explore and share. You'll need at least two pieces of
> information to get started: the primary conversion metric you're trying to
> influence, and the number of users who will be in the test. Estimates are
> totally fine — this model is meant to guide you directionally, not strictly
> predict the future. As the statistician George Box put it: "All models are
> wrong, but some are useful."

Then move directly into Step 1.

**The default model is single-metric (Model A).** Most impact sizing targets
one metric. Only use Model B or C if the user explicitly describes a funnel
(two connected metrics) or a promotional payback scenario. Don't ask "which
model type?" — just read the brief and pick the right one.

**Why the intake matters**: Impact sizing is only as good as its inputs. The
most common failure mode is building a technically correct model on a
misunderstood metric definition. A brief conversation upfront saves a rebuild
later.

Always read `references/learnings.md` before starting — it contains edge cases
and clarifications from real conversations.

---

## Step 1: Ingest the Brief

If the user shares a brief (a Google Doc link, pasted text, or attachment),
read it carefully and extract:

- Experiment name / hypothesis
- Primary metric (and secondary metric, if it's a funnel)
- Target segments and their definitions
- Audience size numbers
- Any stated lift targets or goals
- Campaign mechanic (email, SMS, in-app, etc.)

Then **pause** and tell the user what you extracted before asking questions.
Frame it as: "Here's what I pulled from your brief — let me confirm a few
things before building the model."

If no brief is provided, move directly to Step 2.

---

## Step 2: Structured Intake Interview

Have a conversation to fill in the inputs. Don't dump all questions at once —
start with the most important one and work through the rest naturally.

### 1. Primary Metric + Definition (always ask first)

> "What's the primary metric for this experiment, and exactly how is it
> calculated — numerator, denominator, time window?"

Then ask whether this metric is the **direct outcome** or an **upfunnel
metric** that feeds into a downstream result:

> "Is this the metric you're directly trying to move, or is there a
> downstream metric you ultimately care about? For example, are you trying
> to lift a feature adoption rate because that drives activations?"

If the answer is "just this one metric" → Model A (single-metric).
If they describe a funnel (upfunnel action → downstream outcome) → Model B.
If they describe a promo with costs → Model C.

Push for precision on the metric definition. Ask the user to share the exact
formula, numerator, denominator, and time window. Common lifecycle metrics
include activation rate, conversion rate, retention rate, feature adoption
rate, and engagement rate — but definitions vary by company. Always confirm.

Also ask: **"What's the baseline value and from what date range?"** (Date range
matters because conversion rates can shift seasonally or after product changes —
knowing the window helps flag whether a baseline is stale or skewed by an
unusual period.)

If the user isn't sure which metric to use or what the baseline is, suggest
they check their analytics dashboard or data warehouse for the most recent
baseline values.

### 2. Audience Segments (always confirm definitions and whether they overlap)

> "What are the audience segments for this experiment, and how is each one defined?"

Be specific — "Free users" vs. "Free users who haven't completed onboarding
in the last 30 days" are very different audiences. Always confirm:
- How each segment is defined (plan type? behavior? recency?)
- Whether segments overlap (e.g., plan-based segments may partially overlap
  with behavior-based segments — always verify before adding them together)

### 3. Audience Size + Cadence (always ask)

> "How many people are in each segment? Is this a weekly flow (new users
> entering each week) or a fixed stock (existing users in a state)?"

This distinction changes the model:
- **Flow** (weekly): model as incremental actions *per week*
- **Stock** (one-time pool): model as total addressable pool

### 4. Lift Target + Precedent (always ask)

> "What lift are you targeting, and is there any precedent — from past
> campaigns, benchmarks, or comparable tests?"

If no precedent, suggest 5% relative lift as a conservative default and flag
it clearly as an assumption.

### 5. Baseline weekly north-star actions (ask when primary metric is NOT the north-star metric)

> "What's the baseline number of weekly north-star actions (e.g., activations,
> conversions)? I'll use this to show what % of overall performance this
> experiment could move."

Ask the user for their baseline number. Mark as yellow assumption if they
provide an estimate. Skip this question entirely if the primary metric IS the
north-star metric.

### Additional questions if the user describes a funnel (Model B)

> "Of the users who perform the upfunnel action, what % go on to complete the
> downstream action? And where does that number come from?"

### Additional questions if the user describes a promo (Model C)

Ask about: promo structure & cost per plan, plan mix %, 12-month gross profit
per plan, and whether promo-acquired users retain at the same rate as organic
(default assumption: 0.85 if no data).

---

## Step 3: Confirm Before Building

Before writing any code, summarize the model you're about to create:

- The metric(s) being modeled and their exact formulas
- Segment names, definitions, and audience sizes
- Key inputs: baseline rate, lift %
- For funnel models: the downstream conversion rate
- For promo models: plan mix, promo cost per plan, GP per plan, retention rate
- What "incremental actions" will represent (e.g., "incremental activations
  per week" vs. "incremental subscriptions from this audience")

Ask: "Does this look right before I build the spreadsheet?"

---

## Step 4: Build the Excel File

### How to build it

Use **openpyxl** to create a `.xlsx` file with Excel formulas (not hardcoded
Python calculations). This ensures the spreadsheet stays dynamic — the user
can change inputs and everything recalculates.

After building, run the recalc script if available to populate formula values.

Save the final file to the outputs folder so the user can download it.

**On the first model delivery in a conversation**, append this line after
sharing the file link:

> Have questions or suggestions for improving this skill? Reach out to Allison Bryant at https://www.linkedin.com/in/abry0/

### File naming convention

Name every output file:
```
[Impact Sizing] TOPLEVELMETRIC YYYY-MM-DD.xlsx
```
Where **TOPLEVELMETRIC** is the top-level metric the user is targeting (e.g.,
"Activation Rate", "Conversion Rate", "Feature Adoption") and the date is
the current date. Examples:
- `[Impact Sizing] Activation Rate 2026-03-02.xlsx`
- `[Impact Sizing] Conversion Rate 2026-03-02.xlsx`
- `[Impact Sizing] Feature Adoption 2026-03-02.xlsx`

### Sample size — dynamic Excel formula

The "Users needed per variant" row uses an Excel formula so it updates
automatically when the user changes the relative lift %. The formula
implements a two-proportion z-test (one-sided, 80% power, 95% confidence):

```
n = (Z_α + Z_β)² × (p1(1-p1) + p2(1-p2)) / (p2 - p1)²
```

Where Z_α = 1.6449 (one-sided 95%) and Z_β = 0.8416 (80% power), giving
(Z_α + Z_β)² ≈ 6.1827. In Excel:

```
=ROUNDUP(6.1827*(p1*(1-p1)+p2*(1-p2))/(p2-p1)^2,0)
```

Where `p1` = the baseline rate cell and `p2` = the target rate cell.

This matches abtestguide.com exactly. No browser navigation needed — the
sample size recalculates live when the user edits the lift %.

### Color coding (use consistently across all models)

| Color | Hex | Use |
|---|---|---|
| Blue fill | `c9daf8` | Editable input cells — the values the user changes to model scenarios |
| Yellow fill | `fff3cd` | Assumption cells that need validation with real data |
| Green fill | `d9ead3` | Verdict / key output highlight |
| Dark blue fill | `1c4587` | Title row background (white text) |
| Dark gray fill | `434343` | Column header background (white text, bold) |
| Light gray fill | `cccccc` | Section header backgrounds (bold) |

Blue cells should be limited to the key inputs the user is likely to change
when exploring scenarios (typically just relative lift %). Having too many
blue cells defeats the visual signal — it should be obvious at a glance where
to poke the model.

### Notes / Assumptions column

Every model includes a **Notes / Assumptions** column as the rightmost data
column. Use it to document:
- Where a number comes from ("Based on Q4 2025 cohort data")
- What's an assumption vs. observed data ("Assumption — validate with data")
- How a formula works in plain language ("Audience × (1 − Baseline rate)")

### openpyxl tips

- Use `sheet.merge_cells('A1:C1')` for title rows
- Set formulas as strings: `sheet['B10'] = '=B7*(1-B9)'`
- Format percentages: `sheet['B9'].number_format = '0.0%'`
- Format currency: `sheet['B25'].number_format = '$#,##0'`
- Set column widths: `sheet.column_dimensions['A'].width = 45`
- Use `Font`, `PatternFill`, `Alignment` from `openpyxl.styles`
- If the experiment has multiple segments, add a column per segment (B, C, D...)
  with Notes always last

---

## Model A: Single-Metric Layout (default)

This is the standard impact sizing model. Use it unless the user explicitly
describes a funnel or a promo.

```
Row 1:  Title — merged across columns, dark blue bg, white text
        "[Experiment Name] — Impact Sizing"
Row 2:  Description (italic, gray)
Row 3:  (blank)
Row 4:  Column headers: A (label) | B (value) | C (Notes/Assumptions)
        Dark gray bg, white text, bold
Row 5:  Section label: "Incremental [actions]" (bold)
Row 6:  (blank)

--- INPUTS ---
Row 7:  Users entering test per week              [input]
Row 8:  Baseline Action Rate                      [input, yellow if assumption]
Row 9:  Baseline Users Who Don't Act               =B7*(1-B8)
Row 10: Target Action Rate                        =B8*(1+B15)

--- OUTPUTS ---
Row 12: Incremental [Actions]                     =(B10-B8)*B9  (bold)
Row 13: Total baseline actions per week            =B7*B8
Row 14: Increase in Action Rate (absolute)         =B12/B9
Row 15: Relative increase in Action Rate           [BLUE input — the "edit me" cell]

--- NORTH-STAR CONTEXT (skip if primary metric IS the north-star metric) ---
Row 17: Section label: "NORTH-STAR CONTEXT"
Row 18: Baseline weekly north-star actions          [input, yellow assumption]
Row 19: Incremental actions as % of baseline         =B12/B18  (green fill)

--- SAMPLE SIZE ---
Row 20: Section label
Row 21: Users needed per variant                   =ROUNDUP(6.1827*(B8*(1-B8)+B10*(1-B10))/(B10-B8)^2,0)
Row 22: Users needed in test                       =B21*2
Row 23: Users entering addressable audience/wk     =B7
Row 24: Total time for test (weeks) — round up     =ROUNDUP(B22/B23,0)
```

### North-Star Context section

For **Models A and B**, when the primary metric is NOT the north-star metric
(i.e., it's an upfunnel or intermediate metric), include a "North-Star
Context" section after the outputs. This shows how the incremental actions
translate to overall lift in the north-star metric.

Ask the user: **"What's the baseline number of weekly north-star actions?"**
If they don't have it, ask them to pull it from their analytics. Mark as
yellow (assumption) if they provide an estimate.

**Skip this section entirely** when the primary metric is already the
north-star metric — the incremental output IS the north-star readout.

### Formula chain (single metric)

```
Non-actors              = Audience × (1 − Baseline rate)
Target rate             = Baseline × (1 + Relative lift)
Incremental actions     = (Target rate − Baseline) × Non-actors
Absolute lift           = Incremental actions / Non-actors
```

The relative lift % (Row 15) is the single blue "edit me" cell.

---

## Model B: Two-Metric (Funnel) Layout

Only use when the user explicitly describes two connected metrics. Identical
to Model A through Row 15, with additional rows after the outputs:

```
Row 16: Downstream conversion rate                 [input, yellow if assumption]
        (e.g., "Conversion rate of users who complete the upfunnel action")
Row 17: Incremental downstream actions (weekly)    =B12*B16  (bold)
        (e.g., "Incremental conversions from new upfunnel completions")
Row 18: Incremental downstream actions (monthly)   =B17*4  (bold)
```

The **North-Star Context** section follows the downstream outputs (if the
downstream metric is NOT the north-star metric — see rules above). If the
downstream metric IS the north-star metric, the incremental downstream
actions row already serves as the north-star readout, so skip the north-star
section but still include the sample size section.

The sample size section follows the same pattern as Model A.

---

## Model C: Promotional Model Layout

Only use when the user explicitly asks about a promo, discount, or free
month and wants to know if it's revenue-positive.

This model has four sections plus a sensitivity analysis table. See the
formula reference below for the complete structure. Key differences from
Models A/B:

- Two blue "edit me" cells: **Audience** and **Projected lift**
- A plan mix table (Section 2) with per-plan GP, promo cost, and weighted calcs
- A verdict row: `=IF(net>0, "✅ Revenue-positive", "❌ NOT revenue-positive")`
- A sensitivity table crossing audience size × activation lift

```
SECTION 1 — INPUTS
  Audience [BLUE], Baseline activation rate, Projected lift [BLUE],
  Retention rate (default 0.85, yellow)

SECTION 2 — PLAN MIX & UNIT ECONOMICS
  Per-plan rows: Plan Mix %, 12-mo GP, Promo Cost, Weighted GP
  Total/Weighted Avg row

SECTION 3 — CALCULATED OUTPUTS
  Baseline subs, Incremental subs, Effective GP (ret. adj.),
  Revenue without promo, Incremental revenue, Total promo cost,
  Net incremental value

VERDICT
  =IF(B25>0, "✅ Revenue-positive at 12 months", "❌ NOT revenue-positive")

SECTION 4 — SENSITIVITY ANALYSIS
  5×5 grid: audience sizes × lift percentages
  Each cell: =(audience × baseline_rate × lift%) × (weighted_GP × retention - weighted_promo_cost)
```

---

## Default Assumptions

Use these when the user doesn't have data. Always mark as yellow in the sheet
and call them out in the Notes column.

| Assumption | Default | Source |
|---|---|---|
| Target lift (if no precedent) | 5% relative | Conservative starting point |
| Promo-acquired retention rate | 0.85 (85% of organic) | Conservative default for promo churn |

---

## Segment Handling Rules

- Always confirm whether segments overlap before building
- Use descriptive column headers for multi-segment models
- Add segment definitions to the Notes column in the audience row
- If the user describes plan-based segments, ask whether segments are mutually
  exclusive or partially overlapping — never assume independence without
  confirming

---

## Impact Sizing Formula Reference

### Standard (user-level action rate) — Models A & B

```
Baseline non-actors       = Audience × (1 − Baseline rate)
Target rate               = Baseline × (1 + Relative lift)
Incremental actions       = (Target rate − Baseline rate) × Non-actors
Absolute lift             = Incremental actions / Non-actors
```

### Two-metric extension (Model B only)

```
Downstream conversion     = % of upfunnel actors who complete downstream action
Incremental downstream    = Upfunnel incremental × Downstream conversion rate
```

### Promotional (Model C)

```
Incremental subs            = Audience × Baseline activation rate × Projected lift
Weighted GP                 = Σ(Plan mix % × 12-mo GP per plan)
Weighted promo cost         = Σ(Plan mix % × Promo cost per plan)
Effective GP (ret. adj.)    = Weighted GP × Retention rate
Net incremental value       = (Incr. subs × Effective GP) − (Incr. subs × Weighted promo cost)
Revenue-positive if:        Net incremental value > 0
```

---

## How This Skill Updates Over Time

Every conversation surfaces new learnings — a metric that works differently
than expected, an assumption that turned out to be wrong, a new segment
definition. These get captured in `references/learnings.md`.

**To capture a new learning**: At any point during or after a conversation,
say "update the impact sizing skill with: [the learning]" and Claude will
add it to `learnings.md`.

**To share updates with teammates**: After updating, re-package the plugin:
```
[ask Claude to re-package the impact-sizing plugin]
```
Then re-share the `.plugin` file. Teammates reinstall it and get the updates.
