## Business Problem Statement

The company is a subscription-based digital product business that has launched a new onboarding and activation campaign aimed at improving early user conversion and engagement. Users have been randomly assigned to either the **Control** group (existing onboarding experience) or the **Treatment** group (new campaign experience).

### 1. What decision needs to be made?

Leadership must decide whether the new onboarding campaign (Treatment group) should be rolled out to **all users**, kept as a limited experiment, or not launched broadly at all. In other words, the decision is whether the Treatment experience delivers enough incremental value over the Control experience to justify full deployment.

### 2. Who the decision impacts

- **New users** experiencing onboarding and activation flows, whose early product experience influences their likelihood to convert and stay engaged.
- **Growth and marketing teams**, who design campaigns, manage acquisition budgets, and own conversion targets.
- **Product and UX teams**, responsible for maintaining and iterating the onboarding experience.
- **Customer support / operations**, who handle tickets, refunds, and downstream issues influenced by user experience.
- **Finance and leadership**, who monitor subscription revenue, churn, and profitability.

### 3. What metric should improve

The primary success metric is **conversion to paid** within the first 30 days, measured at the user level via the `convertedtopaid` and `revenue30d` fields. Secondary outcome metrics include:

- **Trial start and onboarding completion** (`startedtrial`, `completedonboarding`) as leading indicators of conversion.
- **Engagement** (`engagementscore`) to capture depth and quality of early product usage.

If the Treatment experience is successful, we expect higher conversion rates, higher trial and onboarding completion rates, and improved engagement compared to the Control group.

### 4. What risks must be monitored

While pursuing higher conversion and engagement, several **guardrail risks** must be controlled:

- **Customer experience risk**  
  Increases in support load (`supporttickets30d`) or refund behavior (`refundrequested`) may signal that the campaign is pushing the wrong users to convert or creating confusion.

- **Revenue quality risk**  
  Short-term revenue lift (`revenue30d`) must not come at the cost of higher refunds or poor long-term satisfaction.

- **Experiment integrity risk**  
  Imbalances across `region`, `devicetype`, `trafficsource` or `plantype` could bias the results if randomization is not well preserved.

- **Operational risk**  
  A more complex onboarding may hurt completion rates or overwhelm support teams even if headline conversion improves.

### 5. What evidence is required before making a recommendation

Before recommending a full rollout, the business needs **rigorous, data-driven evidence** from the experiment, including:

- **Conversion comparison** between Control and Treatment on:
  - Trial start rate (`visitedlandingpage`, `startedtrial`).
  - Onboarding completion (`completedonboarding`).
  - Paid conversion rate and average 30‑day revenue per user (`convertedtopaid`, `revenue30d`).

- **Guardrail evaluation**:
  - Difference in support tickets per user (`supporttickets30d`) between groups.
  - Difference in refund rates (`refundrequested`) between groups.

- **Segment-level analysis**:
  - Performance by `region`, `devicetype`, `trafficsource`, and `plantype` to ensure the Treatment is not only beneficial for a narrow subset of users.

- **Statistical confidence**:
  - Evidence that observed differences are unlikely to be due to random noise (e.g., confidence intervals or significance tests on key metrics).

This evidence will be used to summarize the problem and recommendation in `outputs/recommendation_memo.md`, stating clearly whether the Treatment onboarding should be launched to all users, and under what conditions or safeguards.

## North Star Metric

### Selected North Star Metric

**North Star Metric:** Conversion to paid within 30 days  
Definition: The proportion of new users who upgrade from non‑paying status (e.g., free or trial) to a paid subscription within 30 days of signup.

---

### Why this is the main success metric

- The explicit goal of the onboarding campaign is to improve **user activation and conversion**, not just clicks or page views.  
- Conversion to paid directly captures whether the new onboarding experience successfully turns new signups into **revenue-generating customers**.  
- It naturally incorporates earlier funnel steps (visits, trial starts, onboarding completion): if those steps improve but paid conversion does not, the campaign is not truly successful.

---

### Why other metrics are supporting metrics, not the North Star

Other metrics in the dataset are important, but they are **inputs or guardrails**, not the ultimate measure of success:

- **Visited landing page / started trial / completed onboarding**  
  These are **funnel and activation metrics**. They show whether users are progressing through the experience, but they don’t guarantee that those users become paying customers. They support the North Star by explaining *why* conversion changes.

- **Engagement score**  
  This captures **quality of usage** (time spent, features used, depth of interaction). High engagement is desirable, but if it doesn’t translate into paid conversion, the campaign may be increasing usage without improving business outcomes. Engagement is a supporting metric that helps interpret conversion results.

- **Revenue in 30 days**  
  Revenue per user is closely related to conversion, but can be skewed by a few high‑value users or pricing changes. The conversion rate is a cleaner, more stable North Star for an onboarding experiment, with revenue as a supporting metric.

- **Support tickets and refund requests**  
  These are **guardrail metrics** ensuring the campaign does not harm user experience or lead to problematic conversions. They are critical for safety, but they measure risk, not success.

Because of this, conversion to paid sits at the top, and the other metrics help explain, validate, and safeguard the movement in the North Star.

---

### How this metric connects to business growth

- **Direct link to recurring revenue:** Every additional user who converts to paid becomes a subscriber, contributing to monthly and annual recurring revenue.  
- **Predictor of long-term value:** Early conversion is often strongly correlated with **lifetime value (LTV)** and long‑term retention. Improving the 30‑day conversion rate typically leads to a larger base of engaged paying customers.  
- **Scalable lever:** Onboarding is experienced by every new user. A better onboarding flow that consistently lifts conversion can generate **compounding gains** as acquisition scales.  
- **Operational focus:** Teams across product, growth, and marketing can rally around a single core goal—turn more new users into paid subscribers—while using supporting metrics to refine tactics.

---

### What could go wrong if this metric is optimized blindly

If the team focuses only on “conversion to paid within 30 days” without considering guardrails and supporting metrics, several problems can arise:

- **Poor-fit or pressured conversions:**  
  Aggressive messaging or discounts may push users to convert who don’t truly understand or need the product, leading to high refund rates, low engagement, and future churn.

- **Degraded user experience:**  
  Overloading onboarding with upsell prompts or long forms might increase short-term conversion but frustrate users, driving more support tickets and negative sentiment.

- **Short-term over long-term:**  
  Tactics that spike 30‑day conversion (heavy discounts, time‑limited offers) may hurt long‑term revenue and brand trust if users churn quickly or feel misled.

- **Segment-level harm hidden by averages:**  
  Overall conversion might improve while specific segments (e.g., certain regions, device types, or plan types) see worse outcomes, higher refunds, or more operational issues.

- **Neglect of engagement and product fit:**  
  A campaign that boosts conversions but does not improve engagement may create “paid but inactive” users, which is unsustainable and can distort success metrics.

For these reasons, conversion to paid within 30 days is the **North Star metric**, but it must be interpreted alongside activation, engagement, and guardrail metrics to ensure healthy, sustainable growth.

### Handling missing segment values

In the experiment dataset, missing values started from the `devicetype` column onward. Columns before `devicetype` did not contain blanks.

To keep all rows but make missing segments explicit:

- I filtered the `devicetype` column to show only `(Blanks)` and replaced all blank values with `Unknown` using Ctrl + Enter.
- I repeated the same process for `trafficsource` and `plantype`, replacing blank values with `Unknown`.
- As a result, there are no blank segment values in the cleaned dataset; missing segment information is consistently labeled as `Unknown` and can be tracked separately in analysis.

### Group counts

To check the experiment setup, I created a PivotTable in `experiment_analysis.xlsx` with `experimentgroup` in the rows and a count of `userid` in the values.

This showed how many users were assigned to the Control group and how many to the Treatment group, confirming that both groups have sufficient sample sizes for comparison.

### Duplicate user IDs

To check whether any users appeared multiple times in the experiment dataset, I added two helper columns in `analysis/experiment_analysis.xlsx`:

1. **user_id_count**  
   - I created a `user_id_count` column and used a `COUNTIF` formula to count how many times each `userid` appears in the full `userid` column.  
   - For example, in the first data row the formula was `=COUNTIF($A:$A, A2)` (adjusted for the actual column letter of `userid`).  
   - This gave me a count per row: `1` means the user appears once, values greater than `1` mean the user has multiple rows.

2. **duplicate_flag**  
   - Next, I added a `duplicate_flag` column with a simple `IF` formula to label rows based on `user_id_count`.  
   - For example: `=IF(user_id_count_cell>1, "Duplicate", "Unique")`.  
   - This made it easy to filter the table to show only rows where `duplicate_flag = "Duplicate"`.

Using this approach, I found that **16 users** had duplicate entries in the dataset. These flagged duplicates will be treated carefully in the analysis (for example, by excluding them from the main conversion metrics or reviewing them separately), to avoid counting the same user multiple times in key KPIs.

### Invalid binary values

The dataset documentation does not explicitly label which columns are binary, so I inferred binary fields by inspecting the data and treating any column that only contains 0 and 1 (apart from blanks) as binary.

To make sure these inferred binary fields only contain valid 0/1 entries, I added a combined helper column in `analysis/experiment_analysis.xlsx`:

- I created a `binary_issue_any` column with an `IF` and `OR` formula that checks all the inferred binary fields in each row.
- The formula marks a row as `"Invalid"` if any of the checked columns contains a value outside the allowed range (less than 0 or greater than 1), and `"OK"` otherwise.
- By filtering on `binary_issue_any = "Invalid"`, I can quickly see all rows with at least one problematic binary value.

Rows flagged as `"Invalid"` in `binary_issue_any` will either be corrected (when the intended value is clear from context) or excluded from the main funnel and conversion metrics, so that key KPIs are calculated only from rows with valid 0/1 data in the inferred binary fields.

### Outliers in revenue

I attempted to use the Interquartile Range (IQR) rule on the revenue column to detect outliers. However, both the first and third quartiles (Q1 and Q3) of revenue evaluated to 0, which implies that at least the middle 50% of observations are zero.

As a result, the IQR-based bounds (Q1 − 1.5 × IQR and Q3 + 1.5 × IQR) collapse to 0, and any positive revenue value would be flagged as an outlier. This behaviour reflects the highly zero‑inflated and skewed nature of the revenue data rather than genuine data entry errors.

Because the IQR rule is not informative in this setting, I did not mechanically remove positive revenue values as outliers. Instead, I kept all observed revenues in the dataset and interpret the revenue metrics with the understanding that the distribution is very skewed and dominated by zero values.

### Segment distribution across groups

To check whether the experiment groups are comparable by user segment, I created a PivotTable in `analysis/experiment_analysis.xlsx` with `segment` as rows, `group` (Control vs Treatment) as columns, and a count of `user_id` as values. This table shows that both groups have a similar mix of Basic, Free, and Premium users: for example, in the Control group, 32.18% of users are Basic, 52.09% are Free, and 15.73% are Premium, while in the Treatment group the corresponding shares are 32.87% Basic, 51.47% Free, and 15.66% Premium. Overall, the total distribution across all users is 32.53% Basic, 51.78% Free, and 15.70% Premium, indicating that segments are well balanced between Control (693 users) and Treatment (715 users) and reducing the risk that segment imbalance drives differences in experiment outcomes.

---

## Task 5: Create Experiment Summary

**File:** `outputs/experiment_summary.xlsx`

I created a summary sheet using PivotTables comparing Control vs Treatment across all
required metrics. Binary columns (0/1) were set to Average in the pivot, which
automatically calculates the rate. Rates were formatted as percentages.

### Main Summary

| Metric | Control | Treatment | Difference |
|---|---|---|---|
| User Count | 693 | 715 | +22 |
| Landing Page Visit Rate | 63.64% | 72.59% | +8.95pp |
| Trial Start Rate | 25.11% | 29.09% | +3.98pp |
| Onboarding Completion Rate | 15.58% | 21.26% | +5.68pp |
| Paid Conversion Rate | 3.17% | 6.99% | +3.82pp |
| Avg Revenue per User | $51.75 | $53.88 | +$2.13 |
| Refund Rate | 0.00% | 0.42% | +0.42pp |
| Avg Engagement Score | 57.03 | 62.93 | +5.90 |

### Avg Revenue per Converted User
I created a separate pivot filtered to `converted_to_paid = 1`:

| Group | Avg Revenue per Converted User |
|---|---|
| Control | $1,630.10 |
| Treatment | $770.41 |

Note: Control converters generated significantly higher revenue per person. This is
an important signal — Treatment may be converting lower-value users.

### Avg Days to Convert
Filtered pivot to `converted_to_paid = 1`:

| Group | Avg Days to Convert |
|---|---|
| Control | 8.86 days |
| Treatment | 6.40 days |

Treatment users convert faster, which could indicate the new experience creates
more urgency in the onboarding flow.

### Segment Breakdowns
I created one combined PivotTable with `region`, `device_type`, and `plan_type`
nested in rows, `experiment_group` in columns, and Average of `converted_to_paid`
as values. Key observations:

- Treatment outperforms Control in conversion rate across all four regions
- Mobile users in Treatment show the strongest lift (+6.1pp vs Control mobile)
- North region shows the largest gap (Control 3.45% vs Treatment 8.89%)
- West region shows the smallest gap (Control 3.38% vs Treatment 5.03%)

---

## Task 6: Frame Hypotheses

**File:** `analysis/hypothesis_test_notes.md`

- **H₀:** The new onboarding experience has no effect on paid conversion rate
- **H₁:** The new onboarding experience produces a different paid conversion rate
- **Test type:** Two-tailed — we did not assume Treatment would be better or worse
- **Significance level:** α = 0.05
- **Metric:** Paid conversion rate (`converted_to_paid`)
- **Reason:** Most direct measure of business impact — all other metrics are leading
  indicators but only paid conversion ties directly to revenue

---

## Task 7: Perform Hypothesis Test

**File:** `screenshots/hypothesis_test_output.png`

I used Excel's built-in **Data Analysis Toolpak → z-Test: Two Sample for Means**.

To prepare the data I sorted Sheet2 by `experiment_group` so Control and Treatment
values were in separate contiguous ranges. I then selected each range separately
as Variable 1 (Control) and Variable 2 (Treatment).

**Test inputs:**
- Variable 1: `converted_to_paid` values for Control (693 observations)
- Variable 2: `converted_to_paid` values for Treatment (715 observations)
- Hypothesized mean difference: 0
- Known variance: 0.25 (standard assumption for binary data)
- Alpha: 0.05

**Test output:**

| | Control | Treatment |
|---|---|---|
| Mean | 3.17% | 6.99% |
| Observations | 693 | 715 |
| Z-score | -1.43 | — |
| P-value (two-tail) | 0.152 | — |
| Z critical (two-tail) | 1.96 | — |

**Result:** p-value = 0.152 > 0.05 → **Fail to reject H₀**

The difference is not statistically significant. There is a 15.2% probability the
observed difference occurred by random chance, which exceeds our 5% threshold.

---

## Task 8: Evaluate Guardrail Metrics

I created three separate PivotTables with `experiment_group` in rows and each
guardrail metric as the value field set to Average.

| Metric | Control | Treatment | Risk? |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Low |
| Support Ticket Rate | 21.93% | 37.20% | YES |
| Avg Engagement Score | 57.03 | 62.93 | Positive |

**Key finding:** The support ticket rate in Treatment is 15.27 percentage points
higher than Control. This is a significant guardrail concern — the new onboarding
experience appears to be generating considerably more support load, which may
indicate user confusion or unmet expectations created by the campaign.

Refund rate difference is minimal (0.42pp) and not a major concern at this stage.
Engagement score improvement (+5.90) is a positive signal but does not outweigh
the support ticket risk.

---

## Task 9: Write Recommendation Memo

**File:** `outputs/recommendation_memo.md`

**Final recommendation: Continue Testing — Do not launch yet.**

Reasons:
1. Conversion lift of +3.82pp is promising but not statistically significant (p = 0.152)
2. Support ticket rate spike of +15.27pp in Treatment is a guardrail red flag
3. Avg revenue per converted user is lower in Treatment ($770 vs $1,630) suggesting
   Treatment may be converting lower-value users
4. Sample size is too small — only 22-50 conversions per group for reliable power

Next steps: extend experiment duration, investigate support ticket spike, and
re-run the z-test once 200+ conversions per group are reached.

---

## Screenshots Included

- `screenshots/hypothesis_test_output.png` — z-test output from Excel Data Analysis tool
`screenshots/kpi_tree_preview.png`- kpi_tree_preview

`screenshots/summary_metrics.png`- summary_metrics

---

## Assumptions and Limitations

- Variance assumed at 0.25 for both groups in the z-test (standard binary assumption)
- 16 duplicate user IDs flagged — may indicate some users saw both experiences
- Revenue outlier analysis was not possible due to zero-inflated distribution
- Missing segment values replaced with "Unknown" — may introduce minor bias
- Low absolute conversion counts limit statistical power of the z-test