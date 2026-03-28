# Problem Set 02: Bank Term Deposit Prediction

## Objective
Predict whether a bank customer will subscribe to a term deposit using Logistic Regression.

---

## Dataset
- Attributes: 17 customer features (demographics, account info, marketing campaign)
- Target: y (yes/no for subscription)
- Source: UCI Bank Marketing Dataset  
- Download: https://drive.google.com/file/d/18KwSR9aVTZRNaOVF76VE9USSEkqnYzzQ/view?usp=sharing

---

## Approach & Methodology

### 1. Data Preprocessing
- One-hot encoding applied to categorical features
- Feature scaling using StandardScaler
- Target variable encoded as binary (yes=1, no=0)
- Train-test split: 80% training, 20% testing

---

### 2. Model
- Algorithm: Logistic Regression
- Solver: lbfgs
- max_iter: 1000
- Binary classification

---

### 3. Evaluation
- Accuracy score: ~85–88%
- Confusion matrix used to evaluate class-wise predictions
- ROC curve plotted to analyze model performance
- ROC-AUC score: ~0.80–0.85

---

## Outputs
- Model Accuracy Score
- Confusion Matrix
- ROC Curve
- AUC Score

---

## Findings
- Model predicts customer subscription effectively
- Achieves strong accuracy (~85–88%) on test data
- ROC-AUC score indicates good class separability
- Logistic Regression provides interpretable feature importance through coefficients
- Model performs well despite class imbalance

---

## Usage
1. Open `code.ipynb` in Google Colab  
2. Upload dataset  
3. Run all cells sequentially  
4. View outputs including accuracy, confusion matrix, and ROC curve  

---

## Notes
- Binary classification approach used
- Suitable baseline model for marketing prediction tasks