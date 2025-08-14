# Diabetes Prediction with Logistic Regression

This repository demonstrates a complete workflow for building and evaluating a **Logistic Regression** model to predict diabetes based on the **Pima Indians Diabetes Dataset**.  

The process includes:
- Data loading
- Exploratory Data Analysis (EDA)
- Data cleaning and imputation
- Feature engineering and scaling
- Model training
- Model evaluation
- Saving the trained model and scaler for future use

---

## 📊 Dataset
The dataset used is the **Pima Indians Diabetes Dataset**, which contains various health metrics and an outcome variable indicating whether a patient has diabetes (`1`) or not (`0`).  
You can find the dataset [here](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database).

---

## 📂 Notebook Structure

1. **Importing Necessary Libraries**  
   - Imports all required Python libraries for data manipulation, visualization, modeling, and saving.

2. **Loading the Dataset**  
   - Loads the dataset into a Pandas DataFrame.

3. **Exploring the Dataset (EDA)**  
   - Checks data types, summary statistics, missing values, and visualizes the class distribution.

4. **Data Cleaning and Imputation**  
   - Handles missing values (0s in some columns) by replacing them with NaN and imputing them with column means.

5. **Feature Engineering and Scaling**  
   - Splits data into features (`X`) and target (`y`), applies standard scaling, and saves the scaler for future use.

6. **Train-Test Split**  
   - Splits the scaled data into training and testing sets.

7. **Model Training**  
   - Trains a Logistic Regression model and saves the trained model.

8. **Model Evaluation**  
   - Evaluates performance using Accuracy, Confusion Matrix, Classification Report, and ROC-AUC score.

9. **Visualizing the ROC Curve**  
   - Plots the Receiver Operating Characteristic (ROC) curve.

10. **Summary**  
    - Recaps the steps and provides the location of saved model and scaler files.

11. **Making Predictions**  
    - Demonstrates loading the saved model and scaler to make predictions on new data.

---

## 🚀 How to Use

1. **Clone this repository**  
   ```bash
   git clone https://github.com/your-username/your-repo-name.git
   cd your-repo-name
