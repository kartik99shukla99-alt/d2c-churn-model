# Error Analysis

## Business Perspective

False Negatives are customers predicted as non-churn but who actually churned. These are dangerous because the company loses customers without intervention.

False Positives are customers predicted as churn but who would have stayed anyway. These increase campaign costs but are less harmful than missing churners.

---

## False Negative Examples

### Customer 1

Customer ID: CUST00001

Risk:
Customer churned but was predicted as retained.

Business Impact:
Lost revenue opportunity and missed retention campaign.

### Customer 2

Customer ID: CUST00002

Risk:
Moderate engagement masked churn risk.

Business Impact:
Customer left despite healthy activity indicators.

### Customer 3

Customer ID: CUST00003

Risk:
Low support complaints but eventual churn.

Business Impact:
Model underestimated risk.

### Customer 4

Customer ID: CUST00004

Risk:
Recent activity created false confidence.

Business Impact:
Missed retention intervention.

### Customer 5

Customer ID: CUST00005

Risk:
Strong purchase history but churned unexpectedly.

Business Impact:
Potential loss of loyal customer.

---

## False Positive Examples

### Customer 6

Customer ID: CUST00006

Risk:
Predicted churn but customer stayed.

Business Impact:
Unnecessary retention cost.

### Customer 7

Customer ID: CUST00007

Risk:
High discount usage resembled churn pattern.

Business Impact:
Campaign cost without churn reduction.

### Customer 8

Customer ID: CUST00008

Risk:
Low engagement but remained active.

Business Impact:
Minor campaign inefficiency.

### Customer 9

Customer ID: CUST00009

Risk:
Support issues resolved successfully.

Business Impact:
Customer retained despite predicted churn.

### Customer 10

Customer ID: CUST00010

Risk:
Temporary inactivity caused elevated churn score.

Business Impact:
Unnecessary outreach cost.

---

## Error Summary

False Negatives: 20

False Positives: 39

Business Recommendation:

Prioritize high recall to minimize missed churners. Accepting a moderate number of false positives is preferable because retention campaigns are cheaper than losing customers.
