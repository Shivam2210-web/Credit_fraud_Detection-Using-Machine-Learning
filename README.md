 Credit Card Fraud Detection Using Machine Learning
 Project Overview :
This project focuses on detecting fraudulent credit card transactions using Machine Learning techniques. The main objective is to identify fraudulent transactions and compare the performance of two classification algorithms: Logistic Regression and Random Forest.
The project includes data cleaning, exploratory data analysis (EDA), data preprocessing, handling class imbalance, model training, and performance evaluation.

Dataset Description:

The dataset contains credit card transaction records with the following features:

Time: Time elapsed between the first transaction and the transaction.
V1–V28: Anonymized numerical features.
Amount:Transaction amount.
Class: Target variable (0 = Normal Transaction, 1 = Fraudulent Transaction).
Dataset Information:
Initial records: 284,807
Initial features: 31
Normal transactions: 284,315
Fraudulent transactions: 492
Missing values: 0
Duplicate records removed: 1,081
Records after cleaning: 283,726

The dataset is highly imbalanced, with fraudulent transactions representing approximately 0.17% of the original records.

Project Workflow:

1. Data Cleaning
Checked for missing values.
Identified and removed duplicate records.
Checked data types and target variable values.
Examined transaction amount and time ranges.

Exploratory Data Analysis (EDA)
Performed different types of analysis to understand transaction patterns:
Univariate Analysis:
Statistical analysis of transaction amount and time.
Distribution analysis using histograms.

Bivariate Analysis
Compared transaction amounts across normal and fraudulent transactions.
Used boxplots to examine differences between transaction classes.

Multivariate Analysis
Examined relationships between numerical features.
Created a correlation heatmap.

Outlier Analysis
Used the Interquartile Range (IQR) method to identify outliers in transaction amounts.

3. Data Preprocessing
 Separated independent features and target variable.
Split the data into training and testing sets using stratification.
Applied StandardScaler for feature scaling.
Used Random Under-Sampling to handle class imbalance.

Two sampling strategies were used:
Logistic Regression: Balanced the training classes to 355 normal and 355 fraudulent transactions.
Random Forest: Used a sampling strategy of 0.1, resulting in 3,550 normal and 355 fraudulent training transactions.

4. Machine Learning Models

Logistic Regression
Trained using balanced training data.
Generated predictions on test data.
Evaluated using classification metrics and confusion matrix.

Random Forest Classifier
Trained using under-sampled training data.
Generated predictions on test data.
Evaluated using classification metrics and confusion matrix.

Model Evaluation and Results

The two models were evaluated using Accuracy, Precision, Recall, F1 Score, Confusion Matrix, and ROC-AUC calculations.

 Evaluation Metric 
 Logistic Regression, Random Forest 
 Accuracy  95.66% , 99.87% 
 Precision  3.37%, 57.93% 
 Recall  90.68% ,80.51% 
 F1 Score  6.51% ,67.38% 
ROC-AUC 93.18% , 90.21% 

Key Findings:

- The dataset contains a significant class imbalance, with fraudulent transactions accounting for only approximately 0.17% of the original records.
- Logistic Regression achieved a higher recall of 90.68%, identifying more fraudulent transactions.
- Random Forest achieved the highest accuracy of 99.87%.
- Random Forest achieved a better precision of 57.93% and F1 score of 67.38%.
- Random Forest generated fewer false positives (69) compared to Logistic Regression (3,064).
- Logistic Regression detected 107 fraudulent transactions, whereas Random Forest detected 95.

Conclusion:

Based on the evaluation results, Random Forest demonstrated better overall performance in terms of accuracy, precision, F1 score, and false positive reduction.
However, Logistic Regression achieved higher recall, making it better at identifying fraudulent transactions in this experiment.
The comparison highlights the importance of considering multiple evaluation metrics rather than relying only on accuracy, especially when working with highly imbalanced datasets.

Technologies and Libraries Used:

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Imbalanced-learn
- Jupyter Notebook
