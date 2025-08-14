Diabetes Prediction with Logistic Regression
This notebook demonstrates a complete workflow for building and evaluating a logistic regression model to predict diabetes based on the Pima Indians Diabetes Dataset. The process includes data loading, exploratory data analysis (EDA), data cleaning and imputation, feature engineering and scaling, model training, evaluation, and saving the trained model and scaler for future use.

Dataset
The dataset used in this project is the Pima Indians Diabetes Dataset, which can be found here. The dataset contains various health metrics and an outcome variable indicating whether a patient has diabetes (1) or not (0).

Notebook Structure
The notebook is structured into several steps:

Importing Necessary Libraries: Imports all the required Python libraries for data manipulation, visualization, modeling, and saving.
Loading the Dataset: Loads the Pima Indians Diabetes Dataset into a pandas DataFrame.
Exploring the Dataset (EDA): Performs basic data exploration, including checking data types, summary statistics, missing values, and visualizing the class distribution.
Data Cleaning and Imputation: Handles missing values (represented as 0 in some columns) by replacing them with NaN and then imputing them with the mean of the respective columns.
Feature Engineering and Scaling: Splits the data into features (X) and target (y) and applies standard scaling to the features. The scaler is saved for later use in making predictions on new data.
Train-Test Split: Splits the scaled data into training and testing sets.
Model Training: Trains a Logistic Regression model on the training data. The trained model is saved for future use.
Model Evaluation: Evaluates the trained model using various metrics such as accuracy, confusion matrix, classification report, and ROC-AUC score.
Visualizing the ROC Curve: Plots the Receiver Operating Characteristic (ROC) curve to visualize the model's performance.
Summary: Provides a summary of the completed steps and indicates where the model and scaler files are saved.
Making Predictions: Demonstrates how to load the saved model and scaler and use them to make predictions on new, unseen data samples.


How to Use
Clone this repository.
Open the notebook in Google Colab or a local Jupyter environment with the necessary libraries installed.
Run the cells sequentially to execute the data loading, processing, training, and evaluation steps.
The trained model (diabetes_model.pkl) and scaler (scaler.pkl) will be saved in the notebook environment.
You can use the provided code in the "Making Predictions" section to test the model with your own data samples.


Dependencies
pandas
numpy
matplotlib
seaborn
sklearn
joblib
These dependencies can be installed using pip
