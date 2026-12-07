# Customer Churn Intelligence Platform

### An End-to-End Machine Learning & Explainable AI Project

## 1. Introduction

Customer churn is one of the major challenges faced by businesses, particularly in the banking and financial services industry. Acquiring new customers is often more expensive than retaining existing ones, making customer retention an important business objective.

This project focuses on developing an intelligent Customer Churn Prediction System using Machine Learning and Explainable AI (XAI).

The system predicts the likelihood of a customer leaving the bank, identifies customers with different levels of churn risk, explains the factors influencing individual predictions using SHAP, and generates actionable business recommendations to support customer retention strategies.

Rather than limiting the project to churn prediction, the objective is to develop a complete analytical framework that connects machine learning predictions with practical business decisions.

## 2. Project Objectives

- Develop a machine learning model to predict customer churn.
- Identify important customer characteristics influencing churn.
- Compare multiple classification algorithms and select the best-performing model.
- Optimize model performance through hyperparameter tuning.
- Apply SHAP to explain global and individual customer predictions.
- Segment customers into different churn-risk categories.
- Develop a business recommendation engine for targeted customer retention.
- Build an interactive application to demonstrate the complete workflow.

## 3. Dataset Description

The project uses a Bank Customer Churn dataset containing customer demographic, financial, and banking-related information.

The dataset includes customer attributes such as:

| Feature | Description |
|---|---|
| CreditScore | Customer's credit score |
| Geography | Customer's geographical location |
| Gender | Customer's gender |
| Age | Customer's age |
| Tenure | Number of years with the bank |
| Balance | Customer's bank account balance |
| NumOfProducts | Number of bank products owned |
| HasCrCard | Whether the customer owns a credit card |
| IsActiveMember | Whether the customer is an active member |
| EstimatedSalary | Estimated annual salary |
| Exited | Target variable indicating customer churn |

**Target Variable:**
- 0: Customer retained
- 1: Customer churned

The dataset contains 10,000 customer records, divided into training and testing datasets.

- Training data: 8,000 records
- Testing data: 2,000 records

## 4. Project Workflow

The project was developed through the following stages:

### Phase 1: Data Understanding & Exploratory Data Analysis (EDA)
- Examined dataset structure, dimensions, and data types.
- Analyzed missing values and duplicate records.
- Studied numerical and categorical feature distributions.
- Identified relationships between customer attributes and churn.
- Analyzed churn patterns across different customer segments.

### Phase 2: Data Preprocessing
- Separated independent and dependent variables.
- Identified numerical and categorical features.
- Applied appropriate preprocessing techniques.
- Used StandardScaler for numerical features.
- Applied OneHotEncoder for categorical features.
- Implemented preprocessing using Scikit-learn pipelines and ColumnTransformer.

### Phase 3: Feature Engineering
- Created additional customer-related features.
- Developed loyalty-related indicators.
- Created customer risk-profile features.
- Explored age groups and other customer segmentation variables.
- Evaluated engineered features for their usefulness in prediction and business analysis.

### Phase 4: Train-Test Split
- Divided the dataset into training and testing subsets.
- Used the training data for model development.
- Reserved the testing data for evaluating model performance.
- Ensured preprocessing was fitted on training data to avoid data leakage.

### Phase 5: Model Development & Comparison
Experimented with multiple classification algorithms to identify the most suitable model.

The models were evaluated using classification performance metrics.

### Phase 6: Hyperparameter Tuning
- Selected Random Forest as the best-performing model based on the evaluation results.
- Applied hyperparameter tuning to optimize model parameters.
- Finalized the tuned Random Forest model.

### Phase 7: Model Evaluation
Evaluated the finalized model using:

- Accuracy
- Precision
- Recall
- F1-Score
- Confusion Matrix
- ROC-AUC Score

These metrics were used to understand overall predictive performance and the model's ability to identify customers likely to churn.

### Phase 8: Explainable AI Using SHAP
Implemented SHAP (SHapley Additive exPlanations) to understand how individual features influence model predictions.

**Global Explainability:**
- SHAP Summary Plot
- SHAP Feature Importance
- Identification of major churn drivers

**Local Explainability:**
- Individual customer prediction explanations.
- Identification of features increasing or decreasing churn probability.
- Extraction of the most influential SHAP drivers for individual customers.

### Phase 9: Customer Risk Segmentation
Developed a risk segmentation framework using predicted churn probabilities.

Customers were categorized into four risk groups:

- Low Risk
- Medium Risk
- High Risk
- Critical Risk

This segmentation helps prioritize customers based on their predicted likelihood of churning.

### Phase 10: Business Recommendation Engine
Developed a rule-based recommendation engine that connects customer information, predicted risk categories, and SHAP explanations.

The engine generates targeted business actions based on customer characteristics and churn-related factors.

Examples include:

- Dedicated retention calls.
- Customer engagement campaigns.
- Personalized retention offers.
- Cross-selling opportunities.
- Targeted customer re-engagement.

SHAP drivers are incorporated to provide additional context for customer-specific recommendations.

### Phase 11: Interactive Application
The next development stage is to integrate the complete ML workflow into an interactive Streamlit application.

The planned application will include:

- Customer churn prediction.
- Individual customer risk analysis.
- SHAP-based prediction explanations.
- Business recommendation generation.
- Customer risk and recommendation analytics.

## 5. Technology Stack

| Category | Technologies |
|---|---|
| Programming Language | Python |
| Data Manipulation | Pandas, NumPy |
| Data Visualization | Matplotlib, Seaborn |
| Machine Learning | Scikit-learn |
| ML Algorithm | Random Forest Classifier |
| Hyperparameter Tuning | RandomizedSearchCV |
| Explainable AI | SHAP |
| Data Analysis | Jupyter Notebook |
| Application Development | Streamlit (planned) |

## 6. Model Evaluation Metrics

The finalized Random Forest model was evaluated using the following metrics:

| Metric | Purpose |
|---|---|
| Accuracy | Measures overall correct predictions |
| Precision | Measures how many predicted churners actually churned |
| Recall | Measures how many actual churners were correctly identified |
| F1-Score | Balances precision and recall |
| Confusion Matrix | Shows correct and incorrect classification counts |
| ROC-AUC | Measures the model's ability to distinguish between churn and non-churn customers |

**Final Model:** Tuned Random Forest Classifier.

Actual evaluation scores will be reported here after final verification.

## 7. Key Highlights

1. **End-to-End ML Workflow:** Developed a complete machine learning workflow covering data preprocessing, feature engineering, model comparison, hyperparameter tuning, and evaluation.

2. **Explainable AI Integration:** Used SHAP to understand global model behaviour and explain individual customer churn predictions.

3. **Business-Oriented Recommendations:** Connected ML predictions and SHAP explanations with a recommendation engine to translate predictive insights into actionable customer retention strategies.

## 8. Limitations

- The model is trained on a historical dataset, and actual customer behaviour may change over time.
- Predictions represent estimated churn probabilities, not guaranteed customer behaviour.
- SHAP explains the model's predictions but does not establish causal relationships between customer attributes and churn.
- Business recommendations are generated using predefined rules and may require further validation against real business outcomes.
- The recommendation engine does not currently incorporate real-time customer interactions or transaction history.
- Model performance may vary when applied to customer populations different from the original training dataset.

## 9. Future Improvements

- Develop a complete interactive Streamlit application.
- Integrate real-time customer churn prediction.
- Introduce customer-level SHAP explanations within the application.
- Improve recommendation strategies using business feedback and retention outcomes.
- Explore additional classification algorithms and ensemble techniques.
- Implement model monitoring and periodic retraining.

## 10. Conclusion

This project demonstrates how Machine Learning and Explainable AI can be combined to develop a customer churn intelligence system.

By integrating churn prediction, customer risk segmentation, SHAP-based explanations, and business recommendations, the system aims to move beyond conventional classification and provide meaningful insights that can support customer retention decisions.

The ultimate goal is to bridge the gap between predictive modelling and practical business applications.

---

**Developed using Python, Scikit-learn, Random Forest and SHAP.**
