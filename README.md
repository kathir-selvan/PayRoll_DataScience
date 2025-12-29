# Payroll Project - EDA & ML Analysis

## 1. Objective
Build intelligence into payroll systems using data analysis and machine learning.

---

## 2. Datasets Used

### Salary Dataset
- Used for salary analysis and prediction.
- Key columns: `Position`, `YearsExperience`, `EducationLevel`, `Industry`, `Location`, `Salary_INR`

### HR Attrition Dataset
- Used for employee attrition analysis and prediction.
- Key columns: `Age`, `MonthlyIncome`, `JobRole`, `YearsAtCompany`, `Attrition`

> Cleaned datasets are saved in the `data/` directory.

---

## 3. Tools & Technologies
- Python, Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook

---

## 4. Implementation

### 4.1 Salary Dataset EDA (`EDA_salary.ipynb`)
- Dataset overview, cleaning, and descriptive statistics.  
- Distribution analysis: salary histogram (right-skewed), categorical analysis (Position, Industry, Location).  
- Correlation analysis: experience strongly correlates with salary.  

**Conclusion:** Experience, role, and location influence salary. Dataset ready for regression models.

---

### 4.2 Attrition Dataset EDA (`Attrition_prediction.ipynb`)
- Dataset overview, cleaning, and preprocessing (encoding target variable).  
- Features used: `Age`, `MonthlyIncome`, `JobRole`, `YearsAtCompany`.  
- ML Pipeline: One-hot encoding, Random Forest classifier, train-test split (80-20).  
- Evaluation: Accuracy, Precision, Recall, F1-score.  

**Conclusion:** Attrition prediction model ready for deployment.

---

### 4.3 Payroll Logic (`Payroll_logic.ipynb`)
- Rule-based payroll calculations including daily salary, salary paid, deductions, tax.  
- Assumptions: 22 working days/month, 20 days present/employee.  
- Anomaly detection: flag deductions >30% of salary.  
- Tax calculation: slab-based (≤5,00,000 → 5%, ≤10,00,000 → 10%, >10,00,000 → 20%).  

**Conclusion:** Payroll calculations transparent, anomaly detection improves accuracy.

---

### 4.4 Salary Prediction Model (`Salary_Prediction.ipynb`)
- Input features: `Position`, `YearsExperience`, `EducationLevel`, `Location`  
- Target: `Salary_INR`  
- Regression model trained and evaluated with metrics: MAE, MSE, RMSE, R² score.  

**Conclusion:** Model predicts salary based on role, experience, and location.

---

## 5. Project Conclusion
- End-to-end payroll intelligence system implemented.  
- Covers EDA, salary prediction, attrition prediction, payroll calculations, and anomaly detection.  

