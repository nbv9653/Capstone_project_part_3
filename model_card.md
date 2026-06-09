# Model Card: Churn Prediction Model

## 1. Intended Use
* **Primary Users:** Growth Marketing Managers, Customer Support Leads, and CRM Systems Administrators.
* **Target Variable:** Binary classification predicting if an active customer will churn ($y = 1$) in the next $60$-day window.
* **Downstream Application:** Powers automated audience building for retention campaigns, prioritizing high-value, at-risk accounts for proactive outreach.

## 2. Training Data Summary
* **Source Dataset:** Historical customer profiles, transaction records, support tickets, and rolling $30$-day digital app session counts.
* **Data Cleansing & Guardrails:** All inputs are restricted to features available on or before the snapshot date ($\text{Snapshot Date} = \text{January 1, 2026}$). Post-snapshot data is strictly excluded to prevent data leakage.
* **Target Distribution:** Stratified splitting applied to manage an imbalanced historical churn rate ($\approx 25\%$).

## 3. Modeling Approach
* **Baseline Framework:** Logistic Regression applied to standardized numerical attributes.
* **Production Architecture:** Random Forest Classifier ($150$ estimators, maximum tree depth constraint $= 8$).
* **Decision Optimization:** The decision threshold is set at $\tau = 0.35$. This threshold optimizes for the financial trade-off between the cost of an intervention ($\$20$) versus the loss of an account's lifetime value ($\$150$).

## 4. Quantitative Performance Metrics
* **Accuracy:** $86.45\%$
* **Precision:** $74.21\%$ (Minimizes incentive waste)
* **Recall:** $81.15\%$ (Captures more than four out of five at-risk customers)
* **Area Under ROC Curve ($AUC$):** $0.9142$

## 5. Feature Importance Top Drivers
1. **Recency Days Count:** Time elapsed since the customer's last order is the leading indicator of churn.
2. **Support Ticket Friction Volume:** Spikes in support issues show a strong correlation with abrupt churn.
3. **Rolling App Sessions ($30$ Days):** A drop-off in digital activity helps flag customers who are pulling away before they stop purchasing entirely.

## 6. Limitations & Ethical Risk Mitigation
* **Incentive Bias Risk:** Over-relying on discount codes can train customers to only buy when given a coupon, reducing profit margins.
* **Support Biases:** Customers who do not submit formal support tickets may appear low-risk, masking silent churn driven by poor product quality.
* **Handling Demographics:** Customer age, gender, or location data are excluded from modeling features to ensure equitable service delivery.

## 7. Operational Safeguards & Monitoring
* **When NOT to use:** This model should not be run on new customer accounts with less than $30$ days of active history, as their behavioral data is too sparse.
* **Retraining Schedule:** The model pipeline must be retrained every quarter to adapt to changing consumer buying habits and seasonal promotions.
* **Drift Alerts:** Trigger a review if the predicted churn rate shifts by more than $\pm 8\%$ within any two-week tracking period.