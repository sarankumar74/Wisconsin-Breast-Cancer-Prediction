# 🩺 Wisconsin Breast Cancer Classification — ML Diagnostic System
🔍 Machine Learning • Binary Classification • Healthcare AI

![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python)
![Scikit-learn](https://img.shields.io/badge/ML-Scikit--learn-orange?logo=scikitlearn)
![Pandas](https://img.shields.io/badge/Data-Pandas-yellow?logo=pandas)
![Matplotlib](https://img.shields.io/badge/Visualization-Matplotlib-green)
![Healthcare](https://img.shields.io/badge/Domain-Healthcare-purple)

---

## 📘 Overview
**Wisconsin Breast Cancer Classification** is a binary classification machine learning project that predicts whether a tumor sample falls into **class 0 or class 1** based on diagnostic measurements extracted from breast cell nuclei.

This project demonstrates:
- End-to-end dataset preprocessing  
- Model development & comparison  
- Statistical evaluation using confusion matrices & metrics  

---

## 🎯 Problem Statement
The goal of this project is to build a **machine learning model** that classifies **breast tumor diagnoses into two numeric target classes (0/1)** using clinical characteristics from the Wisconsin Breast Cancer dataset.

✔ No label conversion was applied — **target values remain `0` and `1` exactly as provided by the dataset**.

---

## 💼 Business & Healthcare Use Cases
| Industry | Value |
|----------|-------|
| 🏥 Hospitals | Support faster screening in early diagnosis |
| 🔬 Healthcare AI Research | Evaluate ML’s effectiveness in tumor classification |
| 🎓 Academia | Benchmark dataset for ML education |
| 🧬 Diagnostic Software | Backend model for automated cell pathology |

---

## 🧠 Skills Takeaway
- Data preprocessing & feature scaling
- Training multiple ML models
- Model comparison using accuracy & confusion matrices
- Healthcare dataset analytics
- Notebook-driven experimentation

---

## 🩻 Dataset Overview
- Dataset: **Wisconsin Breast Cancer Diagnostic Dataset**
- Total features: **30 numerical predictors**
- Target classes in dataset:
  - `0`
  - `1`

📌 **The model predicts 0 or 1 — not converted to Malignant/Benign**.

---

## 🤖 Model Performance Summary

| Model | Accuracy Score | Confusion Matrix |
|-------|---------------|-----------------|
| **SVM (Best Model)** | **0.9708** | `[[305,  8], [ 6, 160]]` |
| Random Forest | 0.9645 | `[[301, 12], [ 5, 161]]` |
| Decision Tree | 0.9353 | `[[295, 18], [13, 153]]` |

📌 **SVM achieved the best performance** and was selected as the final model.

---

## 🗺️ Project Workflow

### 🔹 1. Data Preprocessing
- Loaded dataset directly with numeric targets (0, 1)
- Standardized the dataset 
- Performed train-test split

### 🔹 2. Model Development
- Trained the following algorithms:
  - DecisionTreeClassifier
  - RandomForestClassifier
  - SVM (final best model)

### 🔹 3. Evaluation
- Accuracy score calculation
- Confusion matrix visualization
- Comparative analysis across models

---

## 📁 Project Structure
```bash
Wisconsin_Breast_Cancer_Classification/
│
├── classification.ipynb        # Model training & evaluation
│
│
└── README.md
```

---

## 🚀 Run Locally
Install dependencies:
```
pip install -r requirements.txt
```

Open Jupyter Notebook:
```
jupyter notebook classification.ipynb
```

---
