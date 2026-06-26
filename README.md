# 🏠 House Price Prediction using Linear Regression

Predicting house prices using Machine Learning with **Linear Regression**.

This project demonstrates an end-to-end regression workflow, from data preprocessing to model evaluation, using Scikit-Learn. It was built as part of my journey through the **DeepLearning.AI Machine Learning Specialization** to reinforce the concepts of supervised learning with a real-world dataset.

---

## 📌 Project Overview

The objective of this project is to predict the selling price of a house based on various property features such as:

- Number of bedrooms
- Number of bathrooms
- Living area
- Floors
- Waterfront
- House condition
- View
- Square footage above ground

The project follows a complete machine learning pipeline, including data preprocessing, model training, prediction, and evaluation.

---

## 📂 Dataset

**Dataset:** House Sales Prediction Dataset

**Target Variable**
- `price`

**Selected Features**
- `bedrooms`
- `bathrooms`
- `sqft_living`
- `floors`
- `waterfront`
- `view`
- `condition`
- `sqft_above`

---

## 🚀 Workflow

### 1. Data Exploration
- Loaded the dataset using Pandas
- Explored dataset structure
- Checked data types
- Identified missing values

### 2. Data Preprocessing
- Selected relevant features
- Handled missing values (if any)
- Separated features (`X`) and target (`y`)

### 3. Train-Test Split

- 80% Training Data
- 20% Testing Data

### 4. Feature Scaling

Applied **StandardScaler** to standardize numerical features before training the model.

### 5. Model Training

Implemented **Linear Regression** using Scikit-Learn.

```python
from sklearn.linear_model import LinearRegression

model = LinearRegression()
model.fit(X_train, y_train)
```

### 6. Prediction

Generated house price predictions on unseen test data.

### 7. Model Evaluation

Evaluated the model using:

- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

---

## 📊 Results

| Metric | Value |
|---------|------:|
| MAE | 164889.50933156884 |
| MSE | 64433188832.999115 |
| RMSE | 253836.93354789627 |
| R² Score | 0.5737889264086918 |

---

## 📈 Visualization

The project includes an **Actual vs Predicted House Prices** visualization to evaluate how closely the model's predictions match the true values.

---

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-Learn
- Jupyter Notebook

---

## 📚 Key Learnings

Through this project, I learned:

- Regression vs Classification
- Feature Selection
- Data Preprocessing
- Feature Scaling
- Linear Regression
- Model Evaluation Metrics
- Interpreting Regression Results

One of the biggest takeaways from this project was understanding that building a good machine learning model starts with understanding and preparing the data, not just training the algorithm.

---

---

## 🔮 Future Improvements

- Compare Linear Regression with Decision Tree Regressor
- Train a Random Forest Regressor
- Perform Feature Importance Analysis
- Hyperparameter Tuning
- Build a Streamlit web application

---

## 👨‍💻 Author

**Raghav Ratan Yadav**

Final Year Integrated M.Sc. Mathematics | NIT Rourkela

Aspiring Data Scientist | Machine Learning Enthusiast

Feel free to connect and share feedback!
