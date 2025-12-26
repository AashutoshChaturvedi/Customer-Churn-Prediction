📊 Customer Churn Prediction – End-to-End Data Science Project
📌 Problem Statement

Customer churn is a major challenge for subscription-based businesses, directly impacting revenue and growth.
This project aims to predict customer churn probability using historical customer data and enable the business to take proactive retention actions.

📂 Dataset

Dataset: Telco Customer Churn

Records: ~7,000 customers

Features: Demographics, services subscribed, billing & payment behavior

Target Variable: Churn (Yes / No)

🛠️ Approach & Methodology
1️⃣ Data Understanding & EDA

Analyzed target distribution and identified imbalanced data

Checked missing values and data type inconsistencies

Explored relationships between churn and key features

Identified business-relevant patterns and potential churn drivers

2️⃣ Data Cleaning

Removed identifier columns (customerID)

Converted TotalCharges to numeric and handled missing values

Removed duplicate records

Encoded target variable (Churn → Churn_num)

3️⃣ Feature Engineering

Identified categorical and numerical features

Applied One-Hot Encoding to categorical variables

Scaled numerical features (tenure, MonthlyCharges, TotalCharges)

Prepared final feature matrix and target variable

4️⃣ Model Building

Trained a Logistic Regression model as a baseline classifier

Generated churn probabilities using predict_proba

Focused on probability-based decision making rather than raw predictions

5️⃣ Model Evaluation

Evaluated model using:

Confusion Matrix

Precision, Recall, F1-score

ROC–AUC score

Prioritized Recall to minimize missed churners (False Negatives)

6️⃣ Threshold Tuning (Business Optimization)

Compared default threshold (0.5) with a lower threshold (0.4)

Selected threshold based on business risk trade-offs

Improved churn detection by reducing false negatives

7️⃣ Model Explainability

Analyzed Logistic Regression coefficients to understand feature impact

Identified top churn-driving and churn-reducing features

Translated model insights into actionable business recommendations

📊 Model Performance

ROC–AUC Score: ~0.8+

Recall prioritized to capture maximum churn-prone customers

Model demonstrates strong ability to distinguish churners from non-churners

🔍 Key Insights

Customers using Fiber Optic internet show higher churn risk

High total charges and electronic check payment method increase churn likelihood

Long-term contracts significantly reduce churn

Demographic factors (e.g., gender) have minimal impact compared to service and billing behavior

💡 Business Impact

Enables proactive identification of high-risk customers

Helps design targeted retention strategies such as:

Discount offers for high-paying customers

Promotion of long-term contracts

Payment method optimization

Supports data-driven decision making to reduce revenue loss

🚀 Tools & Technologies

Python

Pandas, NumPy

Scikit-learn

Matplotlib, Seaborn

Jupyter Notebook

📌 Final Output

The model outputs a churn probability score for each customer, allowing the business to segment customers into risk buckets and take timely retention actions.

🧠 Author

Aashutosh Chaturvedi
Aspiring Data Scientist | Data Analytics & Machine Learning