# ❤️ Heart Disease Prediction Analysis

This project focuses on analyzing patient health data to predict the likelihood of heart disease using machine learning classification techniques. The goal is to understand key health indicators, preprocess the data correctly, and evaluate model performance using standard metrics.

---

## 📊 Dataset Description

The dataset contains medical attributes related to heart health. Each row represents a patient record, and the target variable indicates the presence or absence of heart disease.

### Key Features:
- Age
- Sex
- Chest pain type
- Resting blood pressure
- Cholesterol level
- Fasting blood sugar
- Resting ECG results
- Maximum heart rate achieved
- Exercise-induced angina
- ST depression
- Slope of ST segment
- Number of major vessels
- Thalassemia

### Target Variable:
- **0** → No heart disease  
- **1** → Presence of heart disease  

---

## 🛠️ Project Workflow

The analysis follows a structured data science pipeline:

### 1️⃣ Data Loading
- Imported the dataset using Pandas
- Performed initial inspection (`head()`, `info()`, `describe()`)

### 2️⃣ Data Cleaning
- Checked for missing values
- Handled inconsistencies and data types
- Ensured data quality before modeling

### 3️⃣ Exploratory Data Analysis (EDA)
- Analyzed distributions of numerical features
- Studied relationships between features and the target variable
- Identified patterns and potential risk factors

### 4️⃣ Feature Scaling
- Applied **StandardScaler** to normalize numerical features
- Ensured fair contribution of all features to the model

### 5️⃣ Model Training
- Split data into training and testing sets
- Trained a classification model to predict heart disease

### 6️⃣ Model Evaluation
- Evaluated performance using:
  - Confusion Matrix
  - Precision
  - Recall
  - F1-score
  - Accuracy
- Interpreted results to assess prediction quality

---

## 📈 Evaluation Metrics Used

- **Confusion Matrix**: Analyzed true positives, false positives, false negatives, and true negatives
- **Classification Report**: Measured precision, recall, F1-score, and support for each class
- **Accuracy**: Overall correctness of the model

---

## ✅ Key Outcomes

- Identified important health indicators influencing heart disease
- Successfully built and evaluated a predictive classification model
- Demonstrated a complete end-to-end machine learning workflow

---

## 🚀 Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib / Seaborn
- Scikit-learn

---

## 📌 Conclusion

This project demonstrates how data preprocessing, feature scaling, and proper evaluation techniques are critical in building reliable medical prediction models. The approach can be extended to other healthcare-related classification problems.

---

## 📂 Repository Usage

1. Clone the repository
2. Install required dependencies
3. Run the notebook or Python script to reproduce results

---

### ⭐ If you found this project useful, consider giving it a star!
