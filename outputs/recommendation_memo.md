# Recommendation Memo: New Onboarding Campaign Experiment

---

## 1. Executive Summary
We ran an A/B test comparing the existing onboarding experience (Control) against a new campaign-based onboarding experience (Treatment) across 1,408 users. While the Treatment group showed a higher observed conversion rate, the result was not statistically significant. We recommend continuing the experiment with a larger sample before making a launch decision.

---

## 2. North Star Metric
**Paid Conversion Rate** — the percentage of users who convert from free/trial to a paid subscription.

This is the primary metric because it directly ties user behavior to revenue. All other metrics (engagement score, trial start rate, onboarding completion) are supporting indicators that help explain why conversion does or does not happen.

---

## 3. KPI Tree Explanation
The conversion funnel flows as follows:

- Total Users
  - Visited Landing Page (Landing Page Visit Rate)
    - Started Trial (Trial Start Rate)
      - Completed Onboarding (Onboarding Completion Rate)
        - Converted to Paid (Paid Conversion Rate)
          - Revenue Generated (Avg Revenue per User)

Each step feeds into the next. A drop at any stage reduces the final conversion rate. The new onboarding experience was designed to improve the middle steps — trial start and onboarding completion — ultimately lifting paid conversion.

---

## 4. Experiment Result Summary

| Metric | Control | Treatment | Difference |
|---|---|---|---|
| Users | 693 | 715 | +22 |
| Paid Conversion Rate | 3.17% | 6.99% | +3.82pp |
| Z-score | -1.43 | — | — |
| P-value (two-tail) | 0.152 | — | — |

---

## 5. Hypothesis Test Interpretation

- **H₀:** No difference in conversion rate between Control and Treatment
- **H₁:** There is a difference in conversion rate
- **Test:** Two-sample z-test, two-tailed, α = 0.05
- **Result:** p-value = 0.152 > 0.05 → Fail to reject H₀

The observed difference of +3.82 percentage points is not statistically significant. There is a 15.2% probability this difference occurred by random chance, which is above our acceptable threshold of 5%.

---

## 6. Guardrail Analysis

| Metric | Control | Treatment | Concern? |
|---|---|---|---|
| Refund Rate | 0.00% | 0.42% | Low risk |
| Support Ticket Rate | 21.93% | 37.20% | YES - needs investigation |
| Avg Engagement Score | 57.03 | 62.93 | Positive signal |

The support ticket rate in the Treatment group is 15 percentage points higher than Control.
This suggests the new onboarding experience may be creating confusion or unmet expectations
for users. This is a guardrail risk that should be investigated before any launch decision.

Refund rate difference is minimal and not a concern at this stage.
Engagement score is higher in Treatment which is a positive indicator.

## 7. Segment-Level Insight

Based on the pivot table analysis across segments:

- **Region:** Conversion rates were relatively consistent across North, South, East, and West in both groups
- **Device Type:** Mobile users showed slightly higher engagement in the Treatment group
- **Plan Type:** Premium plan users in the Treatment group showed the most notable lift in conversion rate compared to Control

No single segment showed a dramatically different response that would warrant a segment-only launch at this stage.

---

## 8. Final Recommendation

**Continue Testing**

While the Treatment group shows a promising lift (+3.82pp), the result is not statistically significant with the current sample size. Launching based on this result carries too much risk of acting on noise rather than a real effect.

---

## 9. Risks and Limitations

- **Small number of conversions:** Only 22-50 conversions per group — far too few for reliable statistical power
- **Short experiment window:** More time may be needed to capture full user behavior cycles
- **Variance assumption:** We assumed equal variance of 0.25 for both groups which may not perfectly reflect actual data variance
- **Segment contamination:** 8 duplicate user IDs were found during data cleaning — these may have been exposed to both experiences

---

## 10. Next Steps

1. Extend the experiment to reach at least 200+ conversions per group for adequate statistical power
2. Investigate duplicate user IDs — determine if any users were exposed to both Control and Treatment
3. Analyze the Premium segment separately — early signal suggests Premium users may respond better to the new experience
4. Monitor secondary metrics — track trial start rate and onboarding completion as leading indicators
5. Re-run the z-test once sufficient sample size is reached