# Employee Attrition Prediction using Machine Learning

This project focuses on predicting employee attrition using machine learning techniques. The main goal of this project is to identify whether an employee is likely to leave the company based on different factors such as monthly income, overtime, work-life balance, job satisfaction, age, and years at the company.

The project was built using the IBM HR Analytics Employee Attrition dataset. During the project, the dataset was cleaned, analyzed, preprocessed, and used to train multiple machine learning models. Different models were compared to check which model performs better for predicting employee attrition.

The project starts with data cleaning and exploratory data analysis (EDA). In the EDA section, important patterns and relationships were identified using graphs and visualizations. Some major observations from the analysis were:

* Employees working overtime showed a higher attrition rate.
* Employees with lower monthly income were more likely to leave the company.
* Poor work-life balance and low job satisfaction were associated with higher attrition.
* Younger employees showed comparatively higher attrition rates.

Since the dataset was imbalanced, SMOTE (Synthetic Minority Oversampling Technique) was used to balance the training data before training the models. This helped improve the performance of the models on minority class prediction.

The following machine learning models were used in this project:

* Logistic Regression
* Decision Tree Classifier
* Random Forest Classifier

After training and evaluation, Random Forest performed the best among all models and was selected as the final model for prediction.

The project also includes a simple employee prediction system where users can enter employee details and the model predicts whether the employee is likely to stay in the company or leave.

## Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn
* Scikit-learn
* Imbalanced-learn

## Project Workflow

1. Data Collection
2. Data Cleaning
3. Exploratory Data Analysis
4. Data Encoding
5. Train-Test Split
6. Handling Imbalanced Data using SMOTE
7. Model Training
8. Model Evaluation
9. Employee Attrition Prediction

## Models Evaluation

The models were evaluated using:

* Accuracy Score
* Confusion Matrix
* Classification Report

## Conclusion

This project helped in understanding the complete machine learning workflow from data preprocessing to model prediction. It also provided practical knowledge about handling imbalanced datasets, feature analysis, and comparing multiple machine learning models. The Random Forest model achieved the best overall performance for predicting employee attrition.
