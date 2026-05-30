<<<<<<< HEAD
# D2C Customer Churn Prediction

## Objective

Build a machine learning model that predicts whether a customer will churn within the next 60 days.

---

## Dataset

Provided D2C customer dataset.

Main file used:

rfm_modeling_snapshot.csv

---

## Workflow

1. Data Loading
2. Leakage Prevention
3. Feature Preparation
4. Train / Validation / Test Split
5. Logistic Regression Baseline
6. Random Forest Model
7. Threshold Selection
8. Feature Importance Analysis
9. Error Analysis
10. Model Saving

---

## Model Performance

Accuracy: 82.44%

Precision: 79.14%

Recall: 88.10%

F1 Score: 83.38%

ROC-AUC: 88.73%

---

## Repository Contents

* churn_model.ipynb
* model.pkl
* metrics.json
* error_analysis.md
* model_card.md
* requirements.txt

---

## Run

```bash
pip install -r requirements.txt
```

Open:

```bash
jupyter notebook notebooks/churn_model.ipynb
```

---

## Final Model

Logistic Regression

Reason:

Achieved higher validation and test performance than Random Forest while maintaining strong interpretability.
=======
# d2c-churn-model
Customer churn prediction modeling and evaluation project
>>>>>>> 32828b09d7716e3d6b7a1b83c2ac254f7149efcb
