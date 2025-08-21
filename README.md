# cosmiicode internship week 7 & 8 ......

# 🏡 House Price Prediction using Machine Learning

## 📌 Project Overview

This project demonstrates how to build and evaluate **machine learning regression models** for predicting house prices using **Python** and **scikit-learn** in **Google Colab**.

The goal is to understand how various housing-related features (income, rooms, age, population, etc.) affect house prices and to create a predictive model that generalizes well to unseen data.

We implement a complete ML workflow:

* Data loading & exploration
* Preprocessing & feature scaling
* Training **Linear Regression** and **Random Forest** models
* Model evaluation using regression metrics
* Hyperparameter tuning (GridSearchCV)
* Visualization of residuals
* Saving and loading trained models
* Making predictions on new/unseen data

This repository serves as a clean, ready-to-run **end-to-end ML pipeline** for regression tasks.

## 📊 Dataset

* By default, the project uses the **California Housing dataset** (`fetch_california_housing` from scikit-learn).
* If the dataset is unavailable (e.g., no internet in Colab), a **synthetic dataset** with similar characteristics is generated using `make_regression`.
* Optionally, users can upload their **own CSV dataset** (e.g., `houses.csv`) with a target column such as `Price`.

### Features (California Housing)

* `MedInc`: Median income in block group
* `HouseAge`: Average house age
* `AveRooms`: Average number of rooms per household
* `AveBedrms`: Average number of bedrooms per household
* `Population`: Block group population
* `AveOccup`: Average household occupancy
* `Latitude`, `Longitude`: Location coordinates
* **Target** → `MedHouseVal`: Median house value (in \$100,000 units)


## ⚙️ Technologies Used

* **Python 3**
* **Google Colab / Jupyter Notebook**
* **Libraries:**

  * `numpy`, `pandas` → Data handling
  * `matplotlib` → Visualization
  * `scikit-learn` → Machine learning models & preprocessing
  * `joblib` → Model saving/loading


## 🚀 Project Workflow

### 1. Data Preparation

* Load dataset (California Housing or fallback synthetic dataset).
* Inspect missing values & statistics.
* Split into **train (80%)** and **test (20%)** sets.

### 2. Preprocessing

* For numerical features → **Median imputation** for missing values.
* **Standard scaling** for Linear Regression.
* Random Forest handles raw numerical values (imputation only).

### 3. Model Training

* **Linear Regression** → interpretable baseline model.
* **Random Forest Regressor** → robust, non-linear model.
* Both models trained using pipelines for reproducibility.

### 4. Evaluation Metrics

We evaluate both training and test performance using:

* **MAE** (Mean Absolute Error)
* **RMSE** (Root Mean Squared Error)
* **R² Score** (Coefficient of Determination)

### 5. Residual Analysis

* Scatter plot of **Residuals vs Predictions** for the best model.
* Helps identify bias and variance issues.

### 6. Hyperparameter Tuning

* Used **GridSearchCV** to optimize Random Forest parameters (`n_estimators`, `max_depth`, `min_samples_split`).
* Selected the model with the best cross-validated R² score.



### 7. Predictions on New Data

* Demonstrated predictions on unseen test samples.
* Saved results to a CSV file (`sample_predictions.csv` or `user_predictions.csv` when using a custom dataset).

## 📈 Results

| Model               | MAE (Test) | RMSE (Test) | R² (Test) |
| ------------------- | ---------- | ----------- | --------- |
| Linear Regression   | \~Higher   | \~Higher    | Lower     |
| Random Forest       | Lower      | Lower       | Higher    |
| Tuned Random Forest | **Best**   | **Best**    | **Best**  |

* **Random Forest (after tuning)** achieved the best performance.
* Residual plots show Random Forest handles non-linear relationships better than Linear Regression.

# Here is my colab notebook link to review code in detail .....
https://colab.research.google.com/drive/1ox5aQDtwWPqCETIpFvQpoBIAAPCVOl1X?usp=sharing



## 🖊️ How to Use

### ▶️ Run on Google Colab

1. Open the notebook in **Google Colab**.
2. Run cells **top-to-bottom**.
3. (Optional) Upload your own dataset (`houses.csv`).


## 🔮 Future Improvements

* Add **XGBoost/LightGBM** for better accuracy.
* Incorporate **categorical features** (one-hot encoding).
* Perform **feature importance analysis**.
* Deploy as a **Flask/FastAPI web app** for real-time predictions.


## ✨ Key Takeaways

* Built an **end-to-end ML regression pipeline** in Python.
* Compared **Linear Regression vs Random Forest**.
* Used **GridSearchCV** for hyperparameter tuning.
* Demonstrated model saving/loading and predictions on new data.
* Code is fully **Colab-ready and error-free**.


## 👨‍💻 Author

**Nayab Akhtar**
