# Iris Flower Classification 🌸

## About the Project
This project uses Machine Learning algorithms to classify Iris flowers based on their sepal and petal measurements.

The Iris dataset contains three flower species:
- Iris Setosa
- Iris Versicolor
- Iris Virginica

The main goal is to explore the dataset, visualize the features, and compare different classification algorithms.

## Technologies & Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Project Steps

1. **Data Loading:** Loaded the Iris dataset using Pandas.
2. **Exploratory Data Analysis (EDA):** Examined the dataset using `info()`, `describe()`, and `value_counts()`.
3. **Data Visualization:** Used Pairplot and Scatterplots to explore relationships between features and flower species.
4. **Data Preprocessing:**
   - Removed the unnecessary `Id` column.
   - Converted categorical species labels into numerical values using LabelEncoder.
5. **Train-Test Split:** Split the dataset into training (75%) and testing (25%) sets.
6. **Feature Scaling:** Applied StandardScaler to scale the training and test data.

## Machine Learning Models

The following classification algorithms were implemented:

- Gaussian Naive Bayes
- Logistic Regression
- Support Vector Machine (SVM) - Linear Kernel
- Support Vector Machine (SVM) - RBF Kernel

## Model Evaluation

The models were evaluated using the following metrics:

- Accuracy Score
- Confusion Matrix
- Classification Report (Precision, Recall, F1-Score)

## Dataset
The project uses the Iris dataset (`11-iris.csv`).

## Purpose
This project helped me practice data preprocessing, exploratory data analysis, data visualization, and classification algorithms using Scikit-learn.
