# 📊 Loan Approval Prediction

## 🚀 Project Overview
Manual loan approvals are **slow, biased, and inconsistent**.  
This project builds a **Loan Approval Prediction Model** using historical applicant data to classify applications as **Approved** or **Rejected**.  

✅ **Impact**:  
- Speeds up screening process  
- Ensures fairness in decision-making  
- Helps banks prioritize strong applicants  

---

## 📂 Dataset
- **Source**: [Kaggle Loan Prediction Dataset](https://www.kaggle.com/datasets)  
- **Size**: ~614 rows, 13 columns  
- **Target Variable**: `Loan_Status` (Y = Approved, N = Rejected)  

---

## 🛠️ Step-by-Step Workflow

### 1. Data Collection
- Loaded dataset from Kaggle  
- Target: Loan_Status  

### 2. Data Cleaning
- Handled missing values:  
  - Numerical → mean/median  
  - Categorical → mode  
- Dropped irrelevant columns (`Loan_ID`)  

### 3. Exploratory Data Analysis (EDA)
- Plotted relationships:  
  - Gender vs Loan Approval  
  - Education vs Loan Approval  
  - Credit History vs Loan Approval  
- Correlation heatmap  
- **Key insight**: `Credit_History` and `ApplicantIncome` strongly influence approval  

### 4. Feature Engineering
- Created **Total_Income = ApplicantIncome + CoapplicantIncome**  
- Applied **log transformation** on skewed features (income, loan amount)  
- Encoded categorical features using **LabelEncoder**  

### 5. Train/Test Split
- 75% training  
- 25% testing  

### 6. Model Training
- Logistic Regression → ~77% accuracy  
- Decision Tree → ~70%  
- Random Forest → ~80%  
- K-Nearest Neighbors (KNN) → ~72%  

### 7. Class Imbalance Handling
- Found imbalance: **Approved (422) vs Rejected (192)**  
- Applied **RandomOverSampler** to balance dataset  
- Results after balancing:  
  - Logistic Regression → ~69%  
  - Decision Tree → ~81%  
  - Random Forest → ~87% ✅ Best Model  
  - KNN → ~72%  

### 8. Model Evaluation
- Metrics: **Accuracy, Precision, Recall, F1-score**  
- Confusion Matrix used for visualization  
- **Best Result**: Random Forest with ~87% accuracy and strong F1-score  

---

## 📈 Results
- **Best Model**: Random Forest  
- **Accuracy**: ~87%  
- **Impact**: Automates loan approval, ensures fairness, and helps banks reduce risk  

---

## 📦 Tech Stack
- **Language**: Python  
- **Libraries**: Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Imbalanced-learn  

---

## ▶️ How to Run
1. Clone this repo:
   ```bash
   git clone https://github.com/your-username/loan-approval-prediction.git
   cd loan-approval-prediction
