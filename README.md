🏠 Boston House Prices – Feature Transformation & Regression Analysis

This project focuses on the Boston Housing dataset and demonstrates how different feature transformations (Box-Cox, Yeo-Johnson) and scaling techniques affect the performance of regression models.

The goal of this assignment is to analyze data distributions, apply transformations to reduce skewness, and compare model performance before and after transformation.

📂 Dataset

Name: Boston Housing Dataset

Target Variable: MEDV (Median value of owner-occupied homes in $1000’s)

Features:

CRIM: per capita crime rate by town

ZN: proportion of residential land zoned for lots

INDUS: proportion of non-retail business acres

CHAS: Charles River dummy variable

NOX: nitric oxides concentration

RM: average number of rooms per dwelling

AGE: proportion of owner-occupied units built prior to 1940

DIS: weighted distance to employment centers

RAD: index of accessibility to radial highways

TAX: property tax rate

PTRATIO: pupil-teacher ratio

B: proportion of population that is Black

LSTAT: % lower status of the population

🔍 Project Workflow

Exploratory Data Analysis (EDA)

Visualized histograms of all numeric features.

Measured skewness to identify non-normal distributions.

Feature Transformation

Applied Box-Cox (for strictly positive features).

Applied Yeo-Johnson (for features with negative values).

Transformation reduced skewness and made features closer to Gaussian.

Scaling & Splitting

Standardized features using StandardScaler.

Performed train-test split (80% training, 20% testing).

Modeling

Built regression models using:

Linear Regression

Ridge Regression

Lasso Regression

Random Forest Regressor

Evaluation

Compared performance before vs. after transformation.

Metrics used: R² Score and RMSE (Root Mean Squared Error).

📊 Results & Insights

Features with high skewness (CRIM, ZN, DIS, LSTAT, etc.) benefited the most from transformations.

Yeo-Johnson transformation worked better for features containing negative values (e.g., AGE, PTRATIO, B).

Models trained on transformed data generally achieved higher R² and lower RMSE, showing improved predictive performance.

Random Forest was the most robust model, but transformations helped especially for linear models.

🚀 Tech Stack

Python

Pandas, NumPy – Data analysis

Matplotlib, Seaborn – Visualization

Scikit-learn – Machine Learning & Transformations

📌 How to Run
# Clone the repository
git clone https://github.com/yourusername/boston-house-prices-transformation.git

# Install dependencies
pip install -r requirements.txt

# Open Jupyter Notebook
jupyter notebook
