**Insurance Charge Prediction**

Predicting individual health-insurance charges from customer demographics and health data using a Gradient Boosting model. The goal was to help an insurer estimate costs and guide customers in planning their healthcare expenses.

**Results**


R² score of 0.94 on the training data — well above the project benchmark of 0.65.

Applied the model to 50 unseen validation records, predicting charges from $2,730 to $32,587 (mean $13,302).

Built a robust cleaning step that handled messy charges values (dollar signs, commas, mixed formats) before modeling.


**Approach**


Data cleaning — stripped $, commas, and whitespace from the charges column and converted to numeric; dropped rows that couldn't be parsed.

Encoding — one-hot encoded categorical features (sex, smoker, region) using pd.get_dummies.

Modeling — trained a GradientBoostingRegressor (300 estimators, learning rate 0.05, max depth 4).

Validation — aligned the validation set to the training columns, generated predictions, and applied a minimum-charge floor as a sanity check.


**Dataset**

Each record describes an insurance customer: age, sex, BMI, number of dependents, smoking status, region, and the medical charges billed. The model predicts charges from the other features.

**Tools**

Python, pandas, NumPy, scikit-learn (GradientBoostingRegressor).

**Files**


Insurance_Charge_Prediction.pdf — full notebook with code, outputs, and results.


**Note**

Completed as a guided data-science project (DataCamp). Shared here as a sample of my modeling and data-cleaning work.
