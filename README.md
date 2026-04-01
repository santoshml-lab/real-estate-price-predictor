![SHAP Graph](https://github.com/santoshml-lab/real-estate-price-predictor/blob/main/predict.png)

🏠 House Price Prediction using Machine Learning
📌 Overview
This project is an end-to-end machine learning pipeline for predicting house prices based on property features like area, bedrooms, floors, and location.
The model was improved significantly from 39% R² to 73% R² using feature selection, feature engineering, and optimization techniques.

🚀 Key Features
Complete ML pipeline (data → preprocessing → training → prediction)
Feature importance–based selection
Step-by-step feature tuning
SHAP analysis for model explainability
Batch prediction support
Real-world workflow implementation

📊 Model Performance
R² Score: 0.73
RMSE: 0.25
MAE: 0.16

🧠 Approach
Started with baseline model (~39% R²)
Applied feature importance to identify key variables
Tested features individually to observe impact
Added important features like floors and city
Improved performance through iterative tuning
Used SHAP plots to understand feature contribution

💡 Insights
Location and property features significantly impact price
Some features may not appear important initially but improve performance when added
Same input features → same prediction (expected model behavior)
