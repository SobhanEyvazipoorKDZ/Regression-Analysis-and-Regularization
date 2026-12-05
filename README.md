# Regression Analysis and Regularization

A Machine Learning project focused on regression analysis, statistical modeling, and regularization techniques using the Boston Housing dataset.

## Project Overview

The main objective of this project is to explore regression methods for predicting house prices and investigate how regularization techniques can improve model performance and reduce overfitting.

The project includes exploratory data analysis, feature analysis, regression modeling, hyperparameter tuning, and model evaluation.

## Dataset

The project uses the **Boston Housing Dataset**, which contains 506 observations and 13 input features related to housing characteristics and socioeconomic conditions.

The target variable is:

- `MEDV`: Median value of owner-occupied homes.

Some of the input features include:

- `CRIM`: Per capita crime rate
- `RM`: Average number of rooms per dwelling
- `AGE`: Proportion of owner-occupied units built before 1940
- `TAX`: Property tax rate
- `PTRATIO`: Pupil-teacher ratio
- `LSTAT`: Percentage of lower-status population

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

## Methodology

### 1. Exploratory Data Analysis (EDA)

- Dataset exploration and statistical analysis
- Feature distribution analysis
- Pairplot visualization
- Correlation matrix and heatmap

### 2. Regression Analysis

- Ordinary Least Squares (OLS) regression
- Feature scaling and standardization
- Training and testing data splitting
- Regression model evaluation

### 3. Regularization Techniques

Implementation and comparison of different regularized regression models:

- **Ridge Regression (L2):** Reduces model complexity by penalizing large coefficients.
- **Lasso Regression (L1):** Applies L1 regularization and can eliminate less important features.
- **Elastic Net:** Combines L1 and L2 regularization.

### 4. Hyperparameter Optimization

- GridSearchCV
- 5-Fold Cross-Validation
- Regularization parameter (`alpha`) tuning

## Model Evaluation

The models are evaluated using the following regression metrics:

- R² Score
- Adjusted R² Score
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- Mean Absolute Error (MAE)

## How to Run

1. Clone the repository:

   git clone https://github.com/SobhanEyvazipourKDZ/Regression-Analysis-and-Regularization.git

2. Install the required libraries:

   pip install numpy pandas matplotlib seaborn scikit-learn statsmodels

3. Make sure the Boston Housing dataset is available.
4. Configure the dataset path in the notebook.
5. Open the Jupyter Notebook in Jupyter or Google Colab.
6. Run the notebook cells sequentially.

## Author

**Sobhan Eyvazipour**

[GitHub](https://github.com/SobhanEyvazipourKDZ)
