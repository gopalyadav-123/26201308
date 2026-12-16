# Data Science Practical Assignment

## Overview
This repository contains three Data Science and Machine Learning practicals based on Kaggle datasets. The practicals cover classification, clustering, data preprocessing, model evaluation and visualization.

## Practical Questions

### Q1. Iris Species Classification – KNN
- **Dataset:** DS08 – Iris Species
- **Algorithm:** K-Nearest Neighbors (KNN)
- **K Value:** 5
- **Features:** Petal Length and Petal Width
- **Preprocessing:** Feature scaling using StandardScaler
- **Visualizations:** 2D Scatter Plot and Confusion Matrix
- **Evaluation:** Accuracy and Confusion Matrix

**Objective:** To classify Iris flower species using the KNN algorithm.

### Q2. Mall Customer Segmentation – K-Means
- **Dataset:** DS11 – Mall Customer Segmentation
- **Algorithm:** K-Means Clustering
- **Features:** Annual Income, Spending Score and Spending-to-Income Ratio
- **Preprocessing:** Standardization
- **Initialization Methods:** Random and K-Means++
- **Seeds:** Three different random seeds
- **Evaluation:** Inertia and Customer Profiles

**Objective:** To group customers according to their income and spending behaviour.

### Q3. Advertising Sales Classification – Logistic Regression
- **Dataset:** DS03 – Advertising
- **Algorithm:** Logistic Regression using Gradient Descent
- **Features:** TV, Radio and Newspaper Advertising Spends
- **Target:** Sales above the training 75th percentile
- **Learning Rates:** Three different learning rates
- **Benchmark:** Scikit-learn Logistic Regression
- **Evaluation:** Accuracy, Precision, Recall, F1-Score and Precision-Recall Curve

**Objective:** To classify advertising sales using manually implemented Logistic Regression and compare its performance with Scikit-learn.

## Exploratory Data Analysis (EDA)

Common EDA steps performed in the practicals:
- Checking dataset shape and information.
- Identifying missing and duplicate values.
- Calculating statistical summaries.
- Analysing feature distributions.
- Creating suitable graphs and visualizations.

## Technologies and Libraries Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Repository Structure

```text
Roll_Number/
│
├── Q1_Iris_KNN.ipynb
├── Q2_Mall_KMeans.ipynb
├── Q3_Advertising_Logistic.ipynb
├── README.md
└── requirements.txt
```

## Installation

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## How to Run

1. Download or clone this repository.
2. Install the required Python libraries.
3. Open Jupyter Notebook.
4. Open the required practical notebook.
5. Run all cells to execute the code and view results.

## Datasets

All datasets are obtained from Kaggle:

1. DS08 – Iris Species: https://www.kaggle.com/datasets/uciml/iris
2. DS11 – Mall Customer Segmentation: https://www.kaggle.com/datasets/vjchoudhary7/customer-segmentation-tutorial-in-python
3. DS03 – Advertising: https://www.kaggle.com/datasets/ashydv/advertising-dataset

## Conclusion

These practicals demonstrate the application of three machine learning algorithms: KNN, K-Means and Logistic Regression. They provide practical knowledge of data analysis, preprocessing, model training, visualization and performance evaluation.

## Author

**Name:** __________________

**Roll Number:** __________________

**Course/Class:** __________________