# Customer Shopping Behaviour Analysis

Analysis of ~3,900 retail transactions to understand **who the profitable
customers are, and where discounting is buying revenue versus destroying margin.**

## Business question
The commercial team asked three things:
1. Which product categories actually drive revenue, and how concentrated is that?
2. Do subscription customers outspend non-subscribers enough to justify the programme?
3. Which discount bands are associated with higher basket value — and which are not?

## Data
- **Source:** public retail customer-behaviour dataset (`data/customer_shopping_behavior.csv`)
- **Size:** ~3,900 rows × 18 columns
- **Grain:** one row per transaction
- **Known issues handled:** missing `Review Rating` (~37 rows), inconsistent `Category`
  casing, `Promo Code Used` missing where no promo applied, mixed date formats.
  Cleaning decisions and reasons are documented in `sql/02_cleaning.sql`.

## Method
1. Loaded into **PostgreSQL**, profiled every column (`sql/01_load_and_explore.sql`)
2. Documented cleaning rules before any analysis (`02_cleaning.sql`)
3. Answered six business questions in SQL (`03_business_questions.sql`)
4. Cross-checked key aggregates in **pandas** (`notebooks/01_eda_and_segmentation.ipynb`)
5. Built a one-page **Power BI** dashboard (`dashboard/`)
6. Wrote a two-page findings memo for a non-technical audience (`memo/`)

## Findings
- **<XX% of revenue comes from the top 3 categories** — <name them>. Concentration here
  means inventory decisions are effectively category decisions.
- **Subscribers spend <₹X> per transaction vs <₹Y> for non-subscribers** (<+Z%>).
  <State whether the gap is large enough to justify the programme.>
- **The <X–Y%> discount band has the highest average order value; beyond <Z%>, AOV does
  not increase** — deeper discounts appear to be giving away margin rather than
  driving bigger baskets.
- **<Age band> has the highest AOV but the lowest transaction count** — small, high-value
  segment; <second band> is the volume segment.
- **Gender differences are <small / not material>**: <numbers>, well within
  observed variance.

## Recommendation
1. **Cap discounting at <Z%>** unless a campaign has a separate acquisition goal —
   beyond that point the basket does not grow.
2. **Target <age band / category>** for AOV-focused campaigns; it already converts at
   the highest value per order.
3. **Re-examine the subscription programme** against <X%> incremental spend — the
   current gap <does / does not> cover the programme cost at observed volumes.

## Limitation
This is **observational, single-period data**. Correlations (e.g. discounts and basket
size) are **not causal** — testing the discount cap needs a holdout experiment.
The dataset has no customer acquisition dates, so true cohort retention cannot be
computed, and no cost/margin data is present, so "profit" here means revenue.

## Stack
PostgreSQL · Python (pandas) · Power BI (DAX) · Git

## Files
| Path | What |
|---|---|
| `sql/01_load_and_explore.sql` | Table creation, import, column profiling |
| `sql/02_cleaning.sql` | Cleaning rules with reasons |
| `sql/03_business_questions.sql` | Six business questions + findings inline |
| `notebooks/01_eda_and_segmentation.ipynb` | EDA, age-band segmentation, cross-checks |
| `dashboard/customer_behaviour.pbix` | One-page Power BI dashboard |
| `memo/findings_and_recommendation.pdf` | Two-page stakeholder memo |
