# 🚀 Prediction of Equipment Failure Using Machine Learning

---

## 📌 Project Overview

In modern industrial environments, equipment reliability is critical for maintaining productivity and minimizing operational costs. Unexpected equipment failures can lead to downtime, financial loss, and safety risks.

This project presents a **Machine Learning-based Predictive Maintenance System** that analyzes historical sensor data and operational parameters to predict equipment failure before it occurs.

The system enables industries to shift from traditional maintenance approaches to **data-driven predictive maintenance**, improving efficiency and reducing downtime.

---

## 🎯 Objectives

* Develop a machine learning model to predict equipment failure
* Analyze sensor data such as temperature, pressure, and vibration
* Compare multiple ML algorithms for best performance
* Improve maintenance planning and reduce unexpected breakdowns
* Build a reliable and interpretable prediction system

---

## ⚙️ Key Features

* 🔧 Predictive maintenance system
* 📊 Real-time data analysis capability
* ⚠️ Early failure detection
* 📈 High accuracy prediction models
* 🧠 Model interpretability using SHAP & LIME
* 🔄 Scalable and adaptable architecture

---

## 🏗️ System Architecture

The system follows a structured workflow:

1. **Data Collection**

   * Collect historical sensor data from equipment

2. **Data Preprocessing**

   * Handling missing values
   * Feature scaling and normalization
   * Encoding categorical variables

3. **Train-Test Split**

   * 80% training data
   * 20% testing data

4. **Model Training**

   * Train multiple machine learning models

5. **Hyperparameter Tuning**

   * Optimize models using GridSearchCV

6. **Model Evaluation**

   * Evaluate using accuracy, precision, recall, F1-score, ROC-AUC

7. **Deployment**

   * Integration with GUI for real-time predictions

---

## 📊 Dataset Description

The dataset used in this project contains:

* 📁 **10,000 records**
* 📌 **12 features**

### 🔑 Key Features:

* Temperature
* Pressure
* Vibration Level
* Current Load
* Voltage Supply
* Operating Hours
* Humidity
* Oil Quality Index

### 🎯 Target Variable:

* `0` → Normal operation
* `1` → Equipment failure

The dataset is clean, well-structured, and suitable for machine learning model development.

---

## 🧠 Machine Learning Models Used

The following supervised learning algorithms were implemented:

### 1. Logistic Regression

* Simple and interpretable
* Best performing model

### 2. Support Vector Machine (SVM)

* Effective for high-dimensional data
* Strong generalization

### 3. Random Forest

* Ensemble learning technique
* Handles nonlinear relationships

### 4. Decision Tree

* Easy to interpret
* Captures decision rules

---

## 📈 Model Performance

| Model               | Accuracy | Precision | Recall | F1 Score |
| ------------------- | -------- | --------- | ------ | -------- |
| Logistic Regression | 99.8%    | 99.9%     | 99.7%  | 99.8%    |
| SVM                 | 98.8%    | 98.6%     | 97.5%  | 98.4%    |
| Random Forest       | 93.7%    | 93.4%     | 94.0%  | 93.7%    |
| Decision Tree       | 90.9%    | 90.9%     | 90.0%  | 90.9%    |

✅ **Best Model: Logistic Regression**

---

## 📊 Evaluation Metrics

The models were evaluated using:

* Accuracy
* Precision
* Recall
* F1-Score
* ROC-AUC

These metrics ensure the reliability and effectiveness of the predictive system.

---

## 🔍 Exploratory Data Analysis (EDA)

* Data distribution analysis
* Correlation heatmaps
* Feature importance visualization
* Detection of patterns in sensor data

EDA helped identify key factors influencing equipment failure.

---

## 🧠 Model Interpretability

To improve transparency and trust:

* **SHAP (SHapley Additive Explanations)**
* **LIME (Local Interpretable Model-agnostic Explanations)**

These techniques explain how features contribute to predictions.

---

## 🛠️ Technologies Used

* 🐍 Python
* 📊 Pandas, NumPy
* 🤖 Scikit-learn
* 📈 Matplotlib, Seaborn
* 🔍 SHAP, LIME

---

## 📂 Project Structure

```
project/
│── internship 2.ipynb
│── README.md
│── dataset.csv
│── report.pdf
```

---

## 🚀 How to Run the Project

1. Clone the repository

```bash
git clone https://github.com/your-username/prediction-of-equipment-failure.git
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the notebook

```bash
jupyter notebook
```

---

## 📌 Conclusion

This project demonstrates that machine learning can effectively predict equipment failure with high accuracy. Logistic Regression emerged as the most reliable model, providing both accuracy and interpretability.

The system can significantly reduce downtime, improve maintenance strategies, and enhance operational efficiency in industrial environments.

---

## 🔮 Future Scope

* Integration with real-time IoT sensors
* Use of Deep Learning (CNN, LSTM)
* Development of interactive dashboards
* Deployment as a web application

---

## ⚠️ Limitations

* Limited dataset size
* No real-time data integration
* Missing external environmental factors
* Computational cost for complex models

---

## 👨‍💻 Author
*Sovita Nayak



---
