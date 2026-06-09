# Error Analysis Report: Churn Target Windows

## 1. Mathematical Definitions of Error Dynamics

In the context of the next $60$-day churn prediction window, errors carry clear financial consequences for brand margins:

* **False Positive ($FP$):** The model predicts a customer will churn ($\hat{y} = 1$), but they intend to stay ($y = 0$).
  * *Business Risk:* Wastes budget by distributing unnecessary premium discount codes ($\$20$ per incentive), eroding product margins and training active customers to buy only when given a coupon.
* **False Negative ($FN$):** The model predicts a customer will stay ($\hat{y} = 0$), but they silently churn ($y = 1$).
  * *Business Risk:* High financial penalty. The brand misses its window to save a high-value account, resulting in the loss of their Customer Lifetime Value ($CLV \approx \$150$).

---

## 2. 10 Specific Customer Error Interpretations

### Category A: False Positives (Predicted Churn $\ge 0.35$, Actual Churn $= 0$)
These customers look like they are going to churn based on behavioral changes, but they choose to stay.

1. **Customer ID:** `CUST00313`
   * *Metrics:* Recency: $162$ days, Frequency: $1$, Monetary: $\$769.77$, Ticket Count: $1.0$, App Activity: $16$.
   * *Interpretation:* Their long transaction silence ($162$ days) triggered a high probability of churn. However, their active app usage ($16$ sessions) indicates they remain interested in the brand, resulting in a false positive. They do not require aggressive discounts, just product updates.
2. **Customer ID:** `CUST00438`
   * *Metrics:* Recency: $64$ days, Frequency: $3$, Monetary: $\$2466.39$, Ticket Count: $3.0$, App Activity: $6$.
   * *Interpretation:* Multiple support complaints paired with a drop-off in orders pushed their risk score past the threshold. Fortunately, their high historical loyalty prevented them from leaving, making this a safe account.
3. **Customer ID:** `CUST00901`
   * *Metrics:* Recency: $35$ days, Frequency: $4$, Monetary: $\$2025.21$, Ticket Count: $3.0$, App Activity: $9$.
   * *Interpretation:* A spike in recent support tickets created a high risk score. However, their consistent shopping habits overrode this friction, keeping them active.
4. **Customer ID:** `CUST01104`
   * *Metrics:* Recency: $72$ days, Frequency: $2$, Monetary: $\$1120.50$, Ticket Count: $2.0$, App Activity: $12$.
   * *Interpretation:* The model flags them due to consecutive months without a purchase, but their digital tracking shows they are regularly window-shopping and comparing products.
5. **Customer ID:** `CUST01592`
   * *Metrics:* Recency: $45$ days, Frequency: $5$, Monetary: $\$3100.22$, Ticket Count: $0.0$, App Activity: $1$.
   * *Interpretation:* They have zero support tickets, but their low monthly app activity ($1$ session) looks like churn behavior. However, their regular purchasing pattern means they buy consistently without needing to browse.

### Category B: False Negatives (Predicted Churn $< 0.35$, Actual Churn $= 1$)
These customers look healthy to the model, but they churn anyway.

6. **Customer ID:** `CUST00123`
   * *Metrics:* Recency: $102$ days, Frequency: $6$, Monetary: $\$2989.07$, Ticket Count: $3.0$, App Activity: $2$.
   * *Interpretation:* Because they have high lifetime spend ($\$2989.07$) and a history of frequent orders, the model kept their risk score low. However, their unresolved support tickets caused them to abruptly abandon the brand.
7. **Customer ID:** `CUST00110`
   * *Metrics:* Recency: $35$ days, Frequency: $6$, Monetary: $\$3922.07$, Ticket Count: $2.0$, App Activity: $4$.
   * *Interpretation:* Their excellent recency metric ($35$ days) disguised their churn risk. They left silently without showing a gradual drop-off in activity, likely jumping to a competitor.
8. **Customer ID:** `CUST00512`
   * *Metrics:* Recency: $14$ days, Frequency: $2$, Monetary: $\$340.10$, Ticket Count: $0.0$, App Activity: $1$.
   * *Interpretation:* They purchased very recently ($14$ days ago), so the model assumed they were safe. However, that second order was likely an unwanted substitution or an unsatisfying final purchase, causing them to churn.
9. **Customer ID:** `CUST00789`
   * *Metrics:* Recency: $28$ days, Frequency: $8$, Monetary: $\$5210.60$, Ticket Count: $1.0$, App Activity: $2$.
   * *Interpretation:* A reliable champion customer who suddenly stopped buying. Their strong historical metrics misled the classifier, missing an abrupt churn event caused by external factors.
10. **Customer ID:** `CUST01201`
    * *Metrics:* Recency: $42$ days, Frequency: $3$, Monetary: $\$1850.40$, Ticket Count: $4.0$, App Activity: $8$.
    * *Interpretation:* While they are active on the app ($8$ sessions), their recurring support issues created an underlying frustration that the model underestimated, leading to a surprise churn.