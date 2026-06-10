# 🏠 Housing Price Prediction Using Machine Learning

## 📌 Project Overview

This project focuses on predicting housing prices using various Machine Learning algorithms. The dataset contains property-related features such as area, bedrooms, bathrooms, stories, parking spaces, furnishing status, and other housing attributes.

The objective is to build and evaluate multiple regression models, compare their performance, and identify the most accurate model for house price prediction.

---

## 🚀 Features

- Data Cleaning and Preprocessing
- Exploratory Data Analysis (EDA)
- Feature Encoding for Categorical Variables
- Outlier Detection and Removal
- Feature Scaling and Normalization
- Correlation Analysis
- Model Training and Evaluation
- Hyperparameter Tuning using GridSearchCV
- Performance Comparison of Multiple Algorithms

---

## 📊 Dataset Features

The dataset includes the following attributes:

- Price
- Area
- Bedrooms
- Bathrooms
- Stories
- Main Road Access
- Guest Room
- Basement
- Hot Water Heating
- Air Conditioning
- Parking
- Preferred Area
- Furnishing Status

---

## ⚙️ Data Preprocessing

The following preprocessing techniques were applied:

### Data Cleaning
- Checked for missing values
- Removed inconsistencies in the dataset

### Feature Encoding
Converted categorical features into numerical values using encoding techniques:

- Main Road
- Guest Room
- Basement
- Air Conditioning
- Preferred Area
- Furnishing Status

### Feature Scaling
- Standardized numerical features to improve model performance.

### Correlation Analysis
- Identified relationships between housing features and target price.

### Outlier Detection
- Detected and removed extreme values to improve prediction accuracy.

---

## 🤖 Machine Learning Models Used

The following regression algorithms were implemented and compared:

1. Linear Regression
2. Decision Tree Regressor
3. Random Forest Regressor
4. Support Vector Regressor (SVR)
5. K-Nearest Neighbors Regressor (KNN)
6. XGBoost Regressor

---

## 📈 Model Evaluation Metrics

Models were evaluated using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- R² Score

---

## 🔧 Hyperparameter Tuning

GridSearchCV was used to optimize model parameters and improve prediction performance.

The tuning process helped identify the best-performing model and optimal parameter combinations.

---

## 🏆 Results

After training and tuning multiple models:

- K-Nearest Neighbors (KNN) Regressor achieved the best performance.
- Achieved approximately **99% R² Score** on the dataset.
- Feature scaling and hyperparameter tuning significantly improved model accuracy.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-Learn
- XGBoost
- Jupyter Notebook

---

## 📂 Project Structure

```text
Housing_Price_Prediction/
│
├── housing_price_prediction.ipynb
├── Housing.csv
├── README.md
│
└── requirements.txt
```

---

## 📥 Installation

### Clone the Repository

```bash
git clone git clone https://github.com/Waseem2212/House_Price_Prediction.git
```

### Navigate to Project Directory

```bash
cd House_Price_Prediction
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Jupyter Notebook

```bash
jupyter notebook
```

---

## 🎯 Future Improvements

- Deploy the model using Streamlit or FastAPI
- Add advanced feature engineering techniques
- Experiment with ensemble learning methods
- Integrate real-world housing datasets

---

## 📚 Learning Outcomes

This project demonstrates:

- End-to-end Machine Learning workflow
- Data preprocessing and feature engineering
- Regression model development
- Hyperparameter optimization
- Model evaluation and comparison

---

## 👨‍💻 Author

**Waseem Ahmed**

Aspiring AI/ML Engineer passionate about Machine Learning, Data Science, and Generative AI.
