# 🏥 Diabetes Hospital Readmission Prediction

> Can we predict which diabetic patients will be readmitted within 30 days?

![Python](https://img.shields.io/badge/Python-3.8+-blue)
![XGBoost](https://img.shields.io/badge/XGBoost-Final_Model-orange)
![AUC](https://img.shields.io/badge/AUC-0.637-yellow)
![Recall](https://img.shields.io/badge/Recall-84%25-brightgreen)
![Status](https://img.shields.io/badge/Status-Complete-success)

## 📌 Overview

Hospital readmission within 30 days is costly for hospitals and dangerous
for patients. This project builds an ML pipeline to identify diabetic
patients at high risk of readmission — so doctors can intervene before
discharge.

**Dataset:** UCI Diabetes 130-US Hospitals (1999–2008)
**Problem:** Binary Classification — Readmitted within 30 days (Yes/No)
**Priority metric:** Recall — missing a high-risk patient is far more
costly than a false alarm.

---

## 📊 Results

| Model | AUC | Recall |
|-------|-----|--------|
| Logistic Regression | 0.548 | 31% |
| Random Forest | 0.595 | 4% |
| **XGBoost** | **0.637** | **84%** |

**Selected Model: XGBoost with threshold=0.2**

From 1,011 high-risk patients — **854 correctly identified**
False Negatives: only 157 missed patients

---

## 🔑 Key Features

| Feature | Description |
|---------|-------------|
| number_inpatient | Previous inpatient visits |
| discharge_disposition_id | Destination after discharge |
| diabetesMed | Diabetes medication prescribed |
| admission_source_id | Source of admission |
| on_insulin | Insulin usage |

---

## 🛠️ Pipeline

Data Loading → Cleaning → Feature Engineering →
SMOTE → Model Training → Threshold Tuning → Evaluation

## 📁 Dataset

- **Source:** UCI ML Repository — 130 US Hospitals
- **Original size:** 101,766 patients, 50 features
- **After cleaning:** 69,666 patients, 23 features
- **Class imbalance:** 7.3% readmitted vs 92.7% not readmitted
- **Solution:** SMOTE oversampling

---

## 🔬 Why AUC is 0.637

This is one of the hardest problems in Healthcare AI.
AUC between 0.60–0.70 is consistent with published literature on this
dataset. Key factors like patient compliance, family support, and
socioeconomic status are not captured in the data.

---

## 🛠️ Technologies

Python | Pandas | NumPy | Scikit-learn | XGBoost | Imbalanced-learn |
Matplotlib | Seaborn

---

## 👤 Author

**Amin Chokzadegan**
- LinkedIn: [linkedin.com/in/amin-chokzadegan](https://www.linkedin.com/in/amin-chokzadegan)
- Kaggle: [kaggle.com/aminchokzadegan](https://www.kaggle.com/aminchokzadegan)

---

## 📄 License

MIT License
