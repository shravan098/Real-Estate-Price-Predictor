# 🏠 Saturn Real Estate Price Predictor

A machine learning project that analyzes real-estate valuation data and predicts the **house price of unit area** using regression models.

## 📌 Project Overview

The **Saturn Real Estate Price Predictor** project uses Python, Pandas, Seaborn, Matplotlib and Scikit-learn to explore real-estate data and build a predictive model.

The notebook performs:

- Data loading and inspection
- Dataset structure and data-type analysis
- Missing-value checking
- Descriptive statistical analysis
- House-price distribution visualization
- Train/test data splitting
- Linear Regression modeling
- Random Forest Regression modeling
- Model comparison using RMSE and R²
- Random Forest feature-importance analysis
- House-price prediction for new property inputs

## 📊 Dataset

The project uses a real-estate valuation dataset containing **414 records and 8 columns**.

### Features

| Column | Description |
|---|---|
| `No` | Record number |
| `X1 transaction date` | Transaction date |
| `X2 house age` | Age of the house |
| `X3 distance to the nearest MRT station` | Distance to the nearest MRT station |
| `X4 number of convenience stores` | Number of nearby convenience stores |
| `X5 latitude` | Property latitude |
| `X6 longitude` | Property longitude |
| `Y house price of unit area` | Target variable: house price per unit area |

The notebook reports **no missing values** across the 8 columns.

> **Note:** The notebook loads the source Excel file using the filename `Copy of Real estate valuation data set.xlsx`. If you want the notebook to run from a fresh clone, place that Excel file in the project root or update the path in the notebook.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

## 🤖 Machine Learning Approach

### 1. Train-Test Split

The data is split into:

- **80% training data:** 331 records
- **20% testing data:** 83 records
- `random_state = 42`

### 2. Linear Regression

Linear Regression is used as a baseline model.

**Result:**
- RMSE: **7.31**
- R² Score: **0.681**

### 3. Random Forest Regression

A Random Forest Regressor with **200 estimators** is trained.

**Result:**
- RMSE: **5.69**
- R² Score: **0.807**

### 🏆 Best Model

**Random Forest Regression** performs better than Linear Regression because it has:

- Lower RMSE: **5.69**
- Higher R²: **0.807**

| Model | RMSE | R² Score |
|---|---:|---:|
| Linear Regression | 7.31 | 0.681 |
| **Random Forest** | **5.69** | **0.807** |

## 🔍 Feature Importance

The Random Forest model identifies the following feature importance:

| Feature | Importance |
|---|---:|
| Distance to nearest MRT station | 0.5703 |
| House age | 0.1700 |
| Latitude | 0.1166 |
| Longitude | 0.0728 |
| Transaction date | 0.0453 |
| Convenience stores | 0.0252 |

### Key Finding

The **distance to the nearest MRT station** is the most influential feature in the trained Random Forest model, with an importance score of approximately **0.57**.

## 🔮 Prediction Example

The notebook also demonstrates prediction for new property inputs.

Example predictions recorded in the notebook include:

- Predicted house price: **47.80 per unit area**
- Another test input: **54.93 per unit area**

These predictions depend on the input property characteristics supplied to the model.

## 📁 Project Structure

```text
saturn-real-estate-price-predictor/
│
├── Saturn_Real_Estate_Price_Predictor.ipynb
├── README.md
├── requirements.txt
├── .gitignore
└── Copy of Real estate valuation data set.xlsx   # Add locally if you have the source dataset
```

## ▶️ How to Run

### 1. Clone the repository

```bash
git clone https://github.com/YOUR_USERNAME/saturn-real-estate-price-predictor.git
cd saturn-real-estate-price-predictor
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open:

```text
Saturn_Real_Estate_Price_Predictor.ipynb
```

### 4. Add the dataset

Place:

```text
Copy of Real estate valuation data set.xlsx
```

in the project root if you want to run the notebook exactly as written.

## 📈 Project Workflow

```text
Raw Real Estate Data
        ↓
Data Loading
        ↓
Data Inspection
        ↓
Missing Value Check
        ↓
Exploratory Data Analysis
        ↓
Train / Test Split
        ↓
Linear Regression
        ↓
Random Forest Regression
        ↓
Model Evaluation
        ↓
Feature Importance
        ↓
House Price Prediction
```

## 💡 Business Insight

The analysis suggests that **property accessibility, particularly distance from the nearest MRT station, is a major predictive factor** in the trained model. Property age and geographic coordinates also contribute meaningfully, while the number of convenience stores has comparatively lower feature importance in this model.

## 🚀 Future Improvements

Possible improvements for a future version:

- Add cross-validation
- Perform hyperparameter tuning for Random Forest
- Test additional models such as Gradient Boosting, XGBoost or Extra Trees
- Add residual/error analysis
- Add interactive visualizations
- Build a Streamlit web application
- Create a user interface where users can enter property details and receive a predicted price
- Add model persistence using Joblib/Pickle
- Improve feature engineering for transaction date and location

## 👨‍💻 Author

**Shravan Arun Jadhav**

Data Analytics / Data Science Project

---

⭐ If you find this project useful, consider giving the repository a star!
