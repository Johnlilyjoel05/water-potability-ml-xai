Project Overview:
  This project focuses on predicting whether water is safe for drinking using machine learning techniques and explainable artificial intelligence methods. The system analyzes physicochemical water quality parameters such as pH, turbidity, hardness, dissolved solids, and conductivity to determine water potability. Multiple machine learning models are evaluated to identify the most accurate prediction model while Explainable AI techniques are used to interpret model predictions and understand the influence of different water quality features.

Dataset:
  The project uses the Water Potability Dataset containing 3276 water samples with multiple water quality indicators. These parameters help determine whether water is potable or not.


Key features include:
 1. pH
 2. Hardness
 3. Turbidity
 4. Organic Carbon
 5. Sulfate
 6. Chloramines
 7. Conductivity
 8. Total Dissolved Solids
 9. Trihalomethanes
 10. Potability (Target Variable)

Technologies Used:
 1. Python
 2. Pandas
 3. NumPy
 4. Scikit-learn
 5. XGBoost
 6. LIME (Explainable AI)
 7. Google Colab / Jupyter Notebook

Machine Learning Models Used:
 1. The project evaluates multiple classification algorithms to compare prediction performance:
 2. Random Forest Classifier
 3. Logistic Regression
 4. K-Nearest Neighbors (KNN)
 5. Decision Tree
 6. AdaBoost
 7. Gradient Boosting
 8. Bagging Classifier
 9. Support Vector Machine (SVM)
10. XGBoost
11. Gaussian Naive Bayes

Model Performance:
  Among the tested models, the Random Forest Classifier achieved the highest accuracy of approximately 69%, making it the most suitable model for predicting water potability in this study.

Explainable AI:
  To improve model transparency, LIME (Local Interpretable Model-Agnostic Explanations) is used to interpret model predictions. This technique helps identify which water quality features contribute the most to determining whether water is potable or not.







