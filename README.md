# Customer Churn Prediction Using Machine Learning

## Project Overview
This project develops a machine learning system to predict customer churn using the IBM Telco Customer Churn dataset. It explores customer characteristics and compares three classification algorithms to identify customers who are likely to leave a telecommunications service.

## Dataset
- Source: IBM Telco Customer Churn Dataset
- Total Records: 7,043
- Original Features: 20 (after removing customerID)
- Target Variable: Churn (Yes/No)
- Missing values were handled during preprocessing.

## Technologies Used
- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Google Colab

## Data Preprocessing
- Removed customerID.
- Converted TotalCharges into numeric format.
- Handled missing TotalCharges values.
- Encoded the target variable.
- Applied StandardScaler to numerical features.
- Applied One-Hot Encoding to categorical features.
- Used stratified train-test splitting (80% training, 20% testing).

## Machine Learning Models
1. Logistic Regression
2. Random Forest Classifier
3. XGBoost Classifier
4. Hyperparameter-tuned Random Forest

## Model Performance

| Model | Accuracy | Precision | Recall | F1-Score | ROC-AUC |
|---|---:|---:|---:|---:|---:|
| Logistic Regression | 80.55% | 65.72% | 55.88% | 60.40% | 84.21% |
| Random Forest | 76.72% | 54.62% | 72.73% | 62.39% | 83.98% |
| XGBoost | 80.55% | 67.24% | 52.14% | 58.73% | 84.52% |
| Tuned Random Forest | 75.87% | 53.09% | 78.07% | 63.20% | 84.17% |

## Best Model
The tuned Random Forest achieved the highest F1-score of 63.20% and recall of 78.07% among the evaluated models.

It identified 292 out of 374 actual churn customers in the test dataset.

## Feature Importance
The most important predictive features identified by the tuned Random Forest included:
- Month-to-month contract
- Customer tenure
- Total charges
- Two-year contract
- Absence of online security

Feature importance indicates predictive contribution and does not establish causation.

## Saved Model Files
- `customer_churn_model.pkl`
- `churn_preprocessor.pkl`

## How to Run
1. Open the notebook in Google Colab.
2. Install the required libraries.
3. Run the notebook cells sequentially.
4. Load the saved model and preprocessing pipeline for predictions.

## Future Improvements
- Further hyperparameter optimization.
- Decision threshold tuning.
- Model explainability using SHAP.
- Deployment through a Flask or Streamlit application.

## Author
Machine Learning and Data Science Portfolio Project.
