# Model Card

## Model Name

Customer Churn Prediction Model

---

## Intended Use

Predict whether a customer will churn within the next 60 days.

The model supports retention teams in prioritizing customer outreach and campaign allocation.

---

## Data Used

Source:
rfm_modeling_snapshot.csv

Number of Customers:
2400

Target Variable:
churn_next_60d

Features Include:

* RFM metrics
* Customer profile attributes
* Support interactions
* Web engagement behavior
* Campaign engagement signals

---

## Leakage Prevention

The model only uses information available on or before the snapshot date.

Excluded:

* customer_id
* snapshot_date
* split
* future target information

No post-snapshot information was used during training.

---

## Models Evaluated

### Baseline

Logistic Regression

### Stronger Model

Random Forest

Final Selected Model:

Logistic Regression

Reason:

Achieved superior validation and test performance compared to Random Forest.

---

## Performance

Accuracy: 0.8244

Precision: 0.7914

Recall: 0.8810

F1 Score: 0.8338

ROC-AUC: 0.8873

Threshold: 0.40

---

## Key Drivers

Top predictive features:

1. return_rate_180d
2. negative_ticket_rate_90d
3. avg_discount_pct_180d
4. ticket_count_90d
5. marketing_consent
6. abandoned_carts_30d
7. campaign_clicks_30d
8. frequency_180d
9. category_diversity_180d
10. avg_rating_180d

---

## Limitations

* Based on historical behavior patterns.
* Customer preferences may change over time.
* External factors are not included.
* Performance may degrade if customer behavior shifts significantly.

---

## Ethical Risks

* Predictions should not be used to deny services.
* Customers should not be unfairly targeted.
* Human review should remain part of retention decisions.

---

## Monitoring Requirements

Monitor:

* Recall
* Precision
* ROC-AUC
* Churn rate changes
* Feature drift

Retraining should occur periodically as new customer behavior data becomes available.

---

## When Not To Use

Do not use for:

* Credit decisions
* Pricing decisions
* Eligibility decisions
* Automated customer exclusion

The model should only support retention planning and customer engagement.
