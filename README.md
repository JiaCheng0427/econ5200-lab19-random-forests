# Tree-Based Models: Random Forests, XGBoost and SHAP

## Objective

I compared different models using the California Housing dataset and used SHAP to understand their predictions.

## Methodology

- Identified and corrected a bug in the model comparison.
- Compared Ridge, Decision Tree, Random Forest and XGBoost.
- Compared impurity-based importance and permutation importance.
- Tuned the random forest using cross-validation.
- Used SHAP values to measure feature importance and direction.
- Used AI to generate a SHAP summary function and checked its results.

## Key Findings

- Feature importance alone cannot support a policy recommendation.
- Latitude was the most important feature in the XGBoost model, with a mean absolute SHAP value of 0.5241 and a direction of -0.9371.
- The AI-generated function passed all three tests in round 1. All 48 numbers matched the expected results.
