# 💼 Salary Prediction Using Machine Learning

An end-to-end Machine Learning project for predicting employee salaries
using multiple regression algorithms and a Deep Neural Network (DNN).
The project follows the **CRISP-DM** methodology from business
understanding through model evaluation.

## 📌 Project Overview

This project develops and compares several machine learning regression
models to predict employee salaries based on demographic, educational,
and professional attributes. It includes comprehensive exploratory data
analysis, preprocessing, feature engineering, model comparison, and a
Deep Neural Network implementation.

## 🎯 Objectives

-   Perform Exploratory Data Analysis (EDA)
-   Clean and preprocess the dataset
-   Engineer predictive features
-   Train and compare multiple regression models
-   Develop a Deep Neural Network (DNN)
-   Evaluate models using standard regression metrics
-   Identify the best-performing model
-   Save trained models for future inference

## 📂 Project Structure

``` text
salary_prediction/
│
├── salaryPrediction.ipynb
├── salary_dataset.csv
├── README.md
├── requirements.txt
├── models/
└── figures/
```

## 📊 Dataset

Typical features include:

-   Age
-   Gender
-   Education Level
-   Years of Experience
-   Job Title

**Target Variable**

-   Salary

## 🔬 Methodology

The project follows the **CRISP-DM** framework:

1.  Business Understanding
2.  Data Understanding
3.  Exploratory Data Analysis
4.  Data Preparation
5.  Model Development
6.  Model Evaluation

## 🤖 Models Implemented

-   Linear Regression
-   Ridge Regression
-   Lasso Regression
-   Decision Tree Regressor
-   Random Forest Regressor
-   Extra Trees Regressor
-   Gradient Boosting Regressor
-   XGBoost Regressor (optional)
-   LightGBM Regressor (optional)
-   Deep Neural Network (TensorFlow/Keras)

## 📈 Evaluation Metrics

-   R² Score
-   Adjusted R²
-   Mean Absolute Error (MAE)
-   Mean Squared Error (MSE)
-   Root Mean Squared Error (RMSE)
-   Cross-validation Performance
-   Training Time
-   Prediction Time

## 📊 Visualisations

-   Target Distribution
-   Histograms
-   Box Plots
-   Violin Plots
-   Scatter Plots
-   Correlation Heatmap
-   Feature Importance
-   Actual vs Predicted
-   Residual Analysis
-   DNN Learning Curves

## 🚀 Installation

``` bash
git clone https://github.com/yourusername/salary-prediction.git
cd salary-prediction

python -m venv venv

# Windows
venv\Scripts\activate

# Linux/macOS
source venv/bin/activate

pip install -r requirements.txt
```

## ▶️ Run

``` bash
jupyter notebook salaryPrediction.ipynb
```

Run all notebook cells sequentially.

## 📦 Main Libraries

-   Python
-   NumPy
-   Pandas
-   Matplotlib
-   Scikit-learn
-   TensorFlow/Keras
-   XGBoost
-   LightGBM
-   Joblib

## 🔮 Future Improvements

-   Hyperparameter optimisation
-   Explainable AI (SHAP)
-   Ensemble learning
-   Model deployment using Flask/FastAPI
-   Docker
-   MLOps pipeline

## 👨‍💻 Author

**Muhammad Bello Kusharki**

PhD Researcher in Computer Science (Artificial Intelligence)

Research Interests:

-   Artificial Intelligence
-   Machine Learning
-   Deep Learning
-   Data Science
-   Software Engineering
-   Cybersecurity
-   AI Governance

## 📄 License

This project is released under the MIT License.

## ⭐ Acknowledgements

Thanks to the open-source communities behind Scikit-learn, TensorFlow,
NumPy, Pandas, and Matplotlib.
