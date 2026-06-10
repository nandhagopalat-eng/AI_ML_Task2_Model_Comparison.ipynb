# AI_ML_Task2_Model_Comparison.ipynb
House Price Prediction using California Housing Dataset with feature scaling, model optimization, and regression model comparison.
Build & Evaluate Multiple Regression Models (House Price Predictor)
Submitted by:Nanda Gopala Reddy
Introduction
This project extends the baseline Linear Regression model by comparing multiple regression algorithms on the California Housing dataset. The objective was to preprocess the data, apply feature scaling, train Linear Regression, Ridge Regression, and Decision Tree models, and compare their predictive performance using RMSE and R² metrics.
Data Preparation
The California Housing dataset containing 20,640 records and 8 predictive features was used. The dataset was split into training and testing subsets before model development.
Training size: (16512, 8)
Testing size: (4128, 8)
Before scaling – MedInc mean: 3.87
After scaling – MedInc mean: 0.0
Model Training and Evaluation
Model	RMSE	R² Score
Linear Regression	0.7456	0.5758
Ridge Regression	0.7456	0.5758
Decision Tree	0.7242	0.5997
Lower RMSE values indicate smaller prediction errors, while higher R² scores represent a greater proportion of explained variance. The Decision Tree model achieved the strongest overall performance.
Results and Visualizations
 
 
Analysis
Linear Regression and Ridge Regression produced identical results, indicating that regularization had minimal impact on this dataset. The Decision Tree model captured non-linear relationships more effectively, resulting in improved accuracy.
Possible Improvements
Future work may include hyperparameter tuning, feature engineering, ensemble methods such as Random Forest or Gradient Boosting, and cross-validation to further improve model robustness.
Conclusion
Among the evaluated models, the Decision Tree Regressor achieved the best performance with the lowest RMSE and highest R² score. The project demonstrated the importance of model comparison and preprocessing in improving predictive accuracy.
