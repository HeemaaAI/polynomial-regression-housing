# 🏠 House Price Prediction using Polynomial Regression

---

## 🚀 Project Overview

This project focuses on predicting house prices using **Polynomial Regression** to capture non-linear relationships between features and the target variable.

Unlike simple Linear Regression, this model improves performance by introducing polynomial features, allowing it to learn complex patterns in the data.

---

## 📊 Dataset

* Source: UCI Housing Dataset
* Contains features such as:

  * CRIM (Crime rate)
  * RM (Average number of rooms)
  * LSTAT (% lower status population)
  * PTRATIO (Pupil-teacher ratio)
* Target:

  * **MEDV → Median House Price**

---

## 🔍 Exploratory Data Analysis (EDA)

* Checked dataset structure and statistics
* Visualized feature distributions
* Built correlation heatmap
* Identified important features affecting house prices
* Detected and handled outliers

---

## ⚙️ Data Preprocessing

* Handled missing values
* Applied **Log Transformation** to reduce skewness
* Used **Outlier Clipping (IQR method)**
* Feature scaling using StandardScaler

---

## 🧠 Models Used

### 1️⃣ Linear Regression (Baseline)

* Simple model for comparison

### 2️⃣ Polynomial Regression

* Added polynomial features to capture non-linear relationships
* Implemented using Scikit-learn Pipeline

---

## 🔥 Model Optimization

* Tested multiple polynomial degrees (1 → 5)
* Selected best degree based on **R² Score**
* Used Cross Validation for better generalization

---

## 📈 Results

| Model                 | R² Score |
| --------------------- | -------- |
| Linear Regression     | ~0.70    |
| Polynomial Regression | ~0.85+   |

📌 Polynomial Regression significantly improved performance.

---

## 📊 Visualizations

* 📉 Feature distributions
* 🔥 Correlation heatmap
* 📦 Boxplots (Outliers detection)
* 📈 Model performance vs polynomial degree
* 🎯 Actual vs Predicted plot

---

## 💾 Model Saving

The final optimized model is saved as:

```bash
best_model.pkl
```

---

## 🛠️ Tech Stack

* Python
* Pandas & NumPy
* Matplotlib & Seaborn
* Scikit-learn

---

## ▶️ How to Run

```bash
pip install -r requirements.txt
jupyter notebook
```

---

## 📌 Key Insights

* RM has strong positive correlation with price
* LSTAT has strong negative correlation
* Outliers significantly affected model performance
* Polynomial features improved prediction accuracy

---

## 🚀 Future Improvements

* Try advanced models (Random Forest, XGBoost)
* Hyperparameter tuning with GridSearchCV
* Deploy using Streamlit
* Add feature importance visualization

---

## 👨‍💻 Author

**Heema 🔥**

---

## ⭐ If you like this project

Give it a star ⭐ on GitHub!
