# Hypothesis Test Notes

## Experiment Overview
Testing whether a new onboarding/campaign experience (Treatment) affects paid conversion rate compared to the existing experience (Control).

---

## 1. Null Hypothesis (H₀)
The new onboarding experience has no effect on paid conversion rate compared to the existing experience.

**H₀: P_treatment = P_control**

---

## 2. Alternate Hypothesis (H₁)
The new onboarding experience produces a different paid conversion rate than the existing experience.

**H₁: P_treatment ≠ P_control**

---

## 3. One-Tailed or Two-Tailed?
**Two-tailed test**

We are checking if Treatment performs differently in either direction (better or worse). No prior assumption was made that the new experience would definitely improve conversions.

---

## 4. Significance Level
**α = 0.05**

We accept a 5% chance of incorrectly rejecting the null hypothesis (Type I error).

---

## 5. Metric Being Tested
**Paid Conversion Rate** — derived from the `converted_to_paid` column.

Calculated as: Users who converted to paid / Total users in group

---

## 6. Reason for Choosing This Metric
Paid conversion rate is the most direct measure of business impact. The purpose of the new onboarding campaign is to increase the number of paying customers. Secondary metrics like engagement score or trial start rate do not reflect actual revenue outcomes.

---

## 7. Interpretation Logic
- If **p-value < 0.05** → Reject H₀ → The difference is statistically significant → Treatment had a real effect
- If **p-value ≥ 0.05** → Fail to reject H₀ → The difference may be due to random chance → No conclusion can be drawn

### Business Decision Rules:
- Significant AND Treatment > Control → **Roll out the new experience**
- Significant AND Treatment < Control → **Revert — the new experience is hurting conversions**
- Not significant → **Run longer or redesign the experiment**

# Hypothesis Test Notes

## Experiment Overview
Testing whether a new onboarding/campaign experience (Treatment) affects paid conversion rate compared to the existing experience (Control).

---

## 1. Null Hypothesis (H₀)
The new onboarding experience has no effect on paid conversion rate compared to the existing experience.

**H₀: P_treatment = P_control**

---

## 2. Alternate Hypothesis (H₁)
The new onboarding experience produces a different paid conversion rate than the existing experience.

**H₁: P_treatment ≠ P_control**

---

## 3. One-Tailed or Two-Tailed?
**Two-tailed test**

We are checking if Treatment performs differently in either direction (better or worse). No prior assumption was made that the new experience would definitely improve conversions.

---

## 4. Significance Level
**α = 0.05**

We accept a 5% chance of incorrectly rejecting the null hypothesis (Type I error).

---

## 5. Metric Being Tested
**Paid Conversion Rate** — derived from the `converted_to_paid` column.

Calculated as: Users who converted to paid / Total users in group

---

## 6. Reason for Choosing This Metric
Paid conversion rate is the most direct measure of business impact. The purpose of the new onboarding campaign is to increase the number of paying customers. Secondary metrics like engagement score or trial start rate do not reflect actual revenue outcomes.

---

## 7. Interpretation Logic
- If **p-value < 0.05** → Reject H₀ → The difference is statistically significant → Treatment had a real effect
- If **p-value ≥ 0.05** → Fail to reject H₀ → The difference may be due to random chance → No conclusion can be drawn

---

## Test Results

| | Control | Treatment |
|---|---|---|
| Users | 693 | 715 |
| Conversion Rate | 3.17% | 6.99% |
| Z-score | -1.43 | |
| P-value (two-tail) | 0.152 | |
| Alpha | 0.05 | |

**Result: Fail to reject H₀ — Not Statistically Significant**

---

## Business Interpretation
Although the Treatment group shows a higher conversion rate (6.99% vs 3.17%), the p-value of 0.152 is greater than our significance threshold of 0.05. This means the observed difference could be due to random chance and is not statistically conclusive.

**Decision: Do not roll out the new experience yet.**

Recommended next steps:
- Run the experiment for a longer period to increase sample size
- Revisit with a minimum of 1,000+ conversions per group for reliable results
- Consider testing secondary metrics like trial start rate or engagement score as supporting evidence