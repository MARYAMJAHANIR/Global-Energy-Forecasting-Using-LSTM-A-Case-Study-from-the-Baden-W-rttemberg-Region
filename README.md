# 📈 Global Forecasting with LSTM: Energy Timeseries from PV & Transformer Loads

This project explores how the **composition of training data** — specifically **heterogeneity** (mixed vs. single sources) and **size** (number of time series) — affects the performance of **global forecasting models** for real-world energy data.

Using actual photovoltaic (PV) production and transformer load timeseries collected in **Baden-Württemberg, Germany**, we developed, trained, and evaluated multiple **LSTM-based forecasting models** in homogeneous (single source) and heterogeneous (mixed source) settings.

> ⚡ This project was developed during a graduate research collaboration between **TH Köln** and **EnBW Datalab**, with the goal of improving real-world forecasting pipelines in energy management.

---

## 🔍 Project Objective

To assess the **impact of training set heterogeneity and size** on the forecast accuracy of LSTM-based models for energy timeseries — specifically:

- Can **information sharing** between different object types (PV + transformers) improve forecasting?
- How does **training on more timeseries** affect accuracy and generalizability?
- Should forecasting models be trained **per series (local models)** or across multiple series (global models)?

---

## 🧪 Approach & Workflow

1. **Dataset**: 70 timeseries (35 PV + 35 transformers), each with:
   - 15-min active power flows
   - Exogenous features: temperature, solar radiation, wind, precipitation
2. **Preprocessing**:
   - Imputation of missing values
   - Feature engineering (PVLib solar angles, calendar, holidays)
   - Scaling and normalization
3. **Modeling**:
   - Built **homogeneous models** (PV-only, Transformer-only) and **heterogeneous models** (PV+Transformer)
   - Used **LSTM** with variable training sizes: n = 5, 15, 30 series
   - Evaluated on in-sample and **reserved out-of-sample datasets**
4. **Evaluation**:
   - Forecast accuracy measured via **Mean Squared Error (MSE)**
   - Visual inspection of predicted vs actual values

---

## 📊 Key Results

- 🟢 **Homogeneous models** worked best for PV datasets (lower MSE).
- 🔵 **Heterogeneous models** performed better on transformer datasets, due to richer pattern generalization from PV data.
- 🔼 Larger training sets (n=30) significantly improved model accuracy and generalization.
- 📉 Minimal MSE difference between train and test predictions — strong **generalization**.

---

## 💡 Insights

- **Information sharing** between timeseries enhances model learning — especially for complex data like transformer loads.
- **PV data**, being more seasonal and linear, performs better with homogeneous models.
- **Transformer data**, with its complex and noisy patterns, benefits from **heterogeneous training**.
- Models are resilient to out-of-sample data when trained on diverse, well-engineered inputs.

---

## 🔧 Tech Stack

- Python
- Pandas / NumPy
- Scikit-learn
- Keras / TensorFlow (LSTM)
- PVLib (solar position features)
- Matplotlib / Seaborn

---

## 🎯 Skills Demonstrated

- Advanced **time series forecasting**
- Building **LSTM** models with variable-length multivariate inputs
- Comparative evaluation of **global vs local models**
- **Feature engineering** for exogenous weather/time data
- Handling of **missing values**, outliers, and noisy sensor data
- Critical **ML evaluation** using real-world energy infrastructure

---

## 📁 Note

The dataset and full project report are **not published** due to academic and corporate confidentiality. This repository only includes an overview of the **methods, insights, and results**.


