# Car Insurance Claim Prediction

## Project Overview

This project uses Machine Learning to predict car insurance claims and estimate potential claim amounts based on customer and insurance-related data.

The goal is to help insurance companies understand claim patterns, assess potential risk, and support data-driven decision-making.

## Objectives

- **Claim Prediction:** Build classification models to predict whether a customer is likely to make an insurance claim.
- **Claim Amount Prediction:** Build regression models to estimate the potential claim amount.
- **Model Evaluation:** Compare different machine learning algorithms and improve their performance through cross-validation and hyperparameter tuning.

## Technologies Used

- Python
- Pandas and NumPy
- Matplotlib and Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Project Workflow

1. **Exploratory Data Analysis (EDA):** Analyzed data distributions, feature relationships, patterns, and outliers.
2. **Data Preprocessing:** Handled missing values, encoded categorical variables, and scaled numerical features.
3. **Feature Analysis:** Examined multicollinearity using Variance Inflation Factor (VIF).
4. **Model Building:** Developed classification and regression models for the two prediction tasks.
5. **Model Optimization:** Used cross-validation, GridSearchCV, and RandomizedSearchCV for model selection and hyperparameter tuning.
6. **Model Evaluation:** Evaluated model performance using appropriate classification and regression metrics.

## Results

| Task | Evaluation Metric | Result |
|---|---|---:|
| Claim Classification | Weighted F1-score | 76.92% |
| Claim Amount Prediction | MAE | 3,515.91 |

*Results are based on the model evaluation recorded in the project notebook.*

## Key Learnings

- Practical implementation of classification and regression algorithms.
- Handling missing values and preprocessing mixed data types.
- Understanding feature relationships and multicollinearity.
- Applying cross-validation and hyperparameter optimization.
- Evaluating machine learning models using appropriate metrics.

## Future Improvements

- Improve model performance through feature selection and advanced feature engineering.
- Perform more rigorous validation to prevent data leakage.
- Explore model interpretability techniques to understand important claim predictors.
- Develop a simple interface for making predictions.

## Author

**Tapash Parida**

