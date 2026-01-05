# 📊 Customer Churn Prediction (End-to-End Machine Learning)

### 📌 Project Overview



Customer churn is a critical business problem where companies aim to identify customers who are likely to stop using their services.

This project builds an end-to-end machine learning pipeline to predict customer churn using demographic, service, and contract-related data.



The goal is not only prediction accuracy but also deriving actionable business insights to reduce churn.

&nbsp;  

#### 🧩 Problem Statement



Predict whether a customer will churn based on historical customer data and identify the key factors influencing churn.



#### 📂 Dataset

#### 

Source: Telco Customer Churn dataset



Size: 7,043 customer records



Target Variable: Churn (0 = No, 1 = Yes)



Key Features



Customer demographics (Gender, Senior Citizen, Dependents)



Account information (Tenure, Contract, Payment Method)



Service usage (Internet Service, Streaming, Tech Support)



Financials (Monthly Charges, Total Charges, CLTV)



### 🔍 Approach \& Methodology

#### 1️⃣ Data Cleaning

#### 

Removed identifier and leakage-prone columns



Converted target variable to numeric format



Handled data type inconsistencies



Verified absence of missing values



#### 2️⃣ Exploratory Data Analysis (EDA)



Analyzed churn distribution



Studied churn by contract type and tenure



Examined impact of monthly charges on churn



Derived business-focused insights



#### 3️⃣ Feature Engineering



One-hot encoded categorical variables



Scaled numeric features where required



Stratified train-test split to handle class imbalance



🤖 Models Implemented

Model	Description

Logistic Regression	Baseline classification model

Random Forest Classifier	Advanced ensemble model capturing non-linear patterns

📈 Model Evaluation



Metrics used:



Precision



Recall



F1-score



ROC-AUC



Model Comparison

Model	ROC-AUC

Logistic Regression	Baseline

Random Forest	Best Performing



The Random Forest model was selected as the final model due to superior predictive performance.



#### ⭐ Key Business Insights



Customers on month-to-month contracts have the highest churn risk



Higher monthly charges increase the likelihood of churn



Longer tenure significantly reduces churn probability



Early-stage customers should be targeted with retention strategies



#### 🛠 Tools \& Technologies



Programming: Python



Libraries: Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn



Environment: Jupyter Notebook



Version Control: Git \& GitHub



📁 Project Structure

customer-churn-prediction-ml/

│

├── data/

│   └── telco\_churn.xlsx

├── notebooks/

│   └── churn\_analysis.ipynb

├── README.md

└── requirements.txt



▶️ How to Run This Project



Clone the repository



git clone https://github.com/your-username/customer-churn-prediction-ml.git





Install dependencies



pip install -r requirements.txt





Run the notebook



jupyter notebook notebooks/churn\_analysis.ipynb



#### 🎯 Final Outcome



Built a complete ML pipeline from raw data to insights



Compared baseline and advanced ML models



Delivered business-relevant recommendations



Demonstrated both Data Analyst and ML Engineering skills



#### 📌 Future Enhancements



Hyperparameter tuning



Handling class imbalance using SMOTE



Model deployment using Flask or FastAPI



Dashboard integration for churn monitoring



👤 Author



Yaswanth

