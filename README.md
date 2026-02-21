# Fraudulent Transaction Prediction Report

---

## 1. Data Cleaning and Preprocessing

### Missing Values
A check for null values was conducted across the 6,362,620 rows; however, the dataset was found to be complete with no missing entries.

### Outliers
Financial variables such as `amount` and `oldbalanceOrg` exhibited extreme right-skewness. These were treated using a **Log Transformation** (`log(x+1)`) to stabilize variance and reduce the impact of extreme values during training.

### Multi-collinearity
Using a **Correlation Matrix**, highly correlated features were identified. For instance, `merchant_indicator` and `type_PAYMENT` showed a perfect negative correlation of `-1.00`, leading to the removal of the redundant indicator to ensure model stability.

---

## 2. Fraud Detection Model Description

### Algorithm
A **Random Forest Classifier** was selected for its ability to handle non-linear relationships and its robustness against overfitting in large datasets.

### Handling Class Imbalance
Given the significant rarity of fraud cases, the model utilized **Class Weighting** (`class_weight='balanced'`) to ensure equal importance was given to the minority fraud class during the learning process.

### Validation Strategy
The model was estimated on calibration data and rigorously tested using **5-Fold Cross-Validation** to ensure generalizability.

---

## 3. Variable Selection

### Methodology
Initial variables were selected based on **Feature Importance scores** generated from a balanced sample of the data.

### Feature Engineering
The variable `errorBalanceOrig` was engineered to capture the mathematical discrepancy in transaction logic:

errorBalanceOrig = (oldbalanceOrg − amount) − newbalanceOrig


### Refinement
Non-predictive features like `isFlaggedFraud` and `name_in_both` were dropped after showing near-zero importance, simplifying the model without losing accuracy.

---

## 4. Model Performance Demonstration

### Primary Metrics
Due to class imbalance, the model was evaluated using:

- **Average Precision (PR-AUC)**
- **F1-Score**

rather than simple accuracy.

### Performance Results

- **Average Precision (PR-AUC):** 0.9963  
- **Mean F1-Score:** 0.9955  

### Visualization
A **Confusion Matrix** was used to monitor the **False Negative Rate**, which is critical for minimizing undetected financial loss.

---

## 5. Key Predictive Factors and Logical Sense

### Key Factors
The top predictors identified are:

- `errorBalanceOrig`
- `newbalanceOrig`
- `oldbalanceOrg`

### Logical Assessment
These factors make logical sense because fraudulent transactions typically involve attempting to move the maximum available balance out of an account.  

The `errorBalanceOrig` serves as a **"signature" of fraud**, representing the moment an account is emptied in a way that deviates from standard transaction behavior.

---

## 6. Prevention and Infrastructure Strategy

### Adopted Preventions

When updating infrastructure, the company should implement:

- **Real-time API Scoring** to decline suspicious transactions before they are finalized.
- **Multi-Factor Authentication (MFA)** triggered specifically for high-risk transaction types like `TRANSFER` and `CASH_OUT`.

### Determining Success

To evaluate these actions, the company should perform **A/B Testing** between the old and new systems, monitoring for:

- A significant reduction in the **False Negative Rate** (undetected fraud)
- A decrease in total financial loss over time

---