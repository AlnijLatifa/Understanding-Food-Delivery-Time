# Understanding Food Delivery Time

## Table of Contents

- [Project Overview](#project-overview)
- [Dataset](#dataset)
- [Project Workflow](#project-workflow)
- [Machine Learning Models](#machine-learning-models)
- [Final Results](#final-results)
- [Technologies Used](#technologies-used)
- [Evaluation Metrics](#evaluation-metrics)
- [Key Findings](#key-findings)
- [How to Run](#how-to-run)
- [Repository Contents](#repository-contents)

## Project Overview
This project focuses on analyzing and predicting food delivery time using data science and machine learning techniques.

The goal is to understand the factors affecting delivery time and build predictive models that estimate delivery duration accurately.

## Dataset

The dataset used in this project was obtained from Kaggle.

- **Source:** [Delivery Dataset – Kaggle](https://www.kaggle.com/datasets/harshadmane/delivery-dataset)
- **Original Records:** 45,584
- **Original Attributes:** 20
- **Data Coverage:** 44 days
- **Target Variable:** `Delivery_Time` (minutes)
- **Records After Cleaning:** 45,493

The dataset was cleaned and preprocessed before being used for exploratory data analysis and machine learning model development.

## Project Workflow
1. Data Cleaning and Preprocessing
2. Exploratory Data Analysis (EDA)
3. Feature Selection
4. Principal Component Analysis (PCA)
5. Model Training and Evaluation
6. Hyperparameter Tuning
7. Model Interpretation

## Machine Learning Models
The following models were evaluated:
- Linear Regression
- Decision Tree
- Random Forest
- XGBoost

## Final Results

| Model | Test MAE | Test RMSE | Test R² |
|---|---:|---:|---:|
| Random Forest | 3.188 | 4.038 | 0.816 |
| XGBoost | 3.198 | 4.038 | 0.816 |

XGBoost was selected based on its slightly better cross-validation MAE and significantly shorter tuning time.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- XGBoost
- Jupyter Notebook

## Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

## Key Findings
- Weather conditions and road traffic density were among the most influential features.
- Using all selected features provided better predictive performance than using weather and traffic alone.
- Group-based data splitting was used to prevent delivery-person overlap between training and testing sets.

## Repository Contents
- `Understanding_Food_Delivery_Time.ipynb`: Complete data analysis, preprocessing, model development, and evaluation.

 ## How to Run

1. Clone this repository using `https://github.com/AlnijLatifa/Understanding-Food-Delivery-Time.git`.
2. Navigate to the project folder using `cd understanding-food-delivery-time`.
3. Install the required libraries using `pip install -r requirements.txt`.
4. Download the dataset from [Kaggle](https://www.kaggle.com/datasets/harshadmane/delivery-dataset).
5. Open Jupyter Notebook using `jupyter notebook`.
6. Run the notebook cells to reproduce the analysis and model results.

---
**Project:** Understanding Food Delivery Time
