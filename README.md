# ⚡ AI-Based Power Generation Forecasting in Captive Thermal Power Plant

## 📌 Project Overview

This project focuses on forecasting power generation in a captive thermal power plant using advanced time-series and deep learning techniques.

The objective is to improve prediction accuracy and support data-driven decision-making by leveraging historical operational data, coal quality parameters, and environmental conditions.

The study compares traditional statistical models with deep learning approaches to identify the most effective forecasting technique.

---

## 🎯 Objectives

- Analyze power plant operational data and identify key influencing factors  
- Perform exploratory data analysis (EDA) to understand patterns and relationships  
- Develop forecasting models using:
  - ARIMA (Statistical Model)
  - LSTM (Deep Learning Model)
  - GRU (Deep Learning Model)  
- Evaluate and compare model performance using standard metrics  
- Identify the best model for real-world implementation  

---

## 📊 Dataset Description

The dataset consists of daily operational data from June 2025 to January 2026 and includes:

- Power Generation (Target Variable)
- Coal Quality Parameters:
  - Fixed Carbon (FC)
  - Volatile Matter (VM)
  - Moisture
  - Ash
  - Gross Calorific Value (GCV)
- Ultimate Analysis:
  - Carbon (C), Hydrogen (H₂), Sulfur (S), Nitrogen (N₂)
- Operational Parameters:
  - Auxiliary Power Consumption
  - Water Consumption
  - Oil Consumption
- Environmental Parameters:
  - Ambient Temperature (Dry/Wet Bulb)

---

## 🔍 Exploratory Data Analysis (EDA)

EDA was performed to understand:

- Generation trends over time  
- Distribution of generation values  
- Missing data patterns  
- Correlation between variables  

### Key Insights:

- Power generation operates within a stable range with periodic fluctuations  
- Coal quality significantly impacts plant efficiency  
- Strong correlations exist between GCV, moisture, ash, and generation  
- Time-series shows both trend and seasonal behavior  

---

## ⚙️ Models Implemented

### 1️⃣ ARIMA (Auto-Regressive Integrated Moving Average)
- Captures linear time-series patterns  
- Works well for trend-based forecasting  
- Limited in handling nonlinear relationships  

---

### 2️⃣ LSTM (Long Short-Term Memory)
- Deep learning model for time-series forecasting  
- Captures long-term dependencies and nonlinear relationships  
- Suitable for multivariate industrial datasets  

---

### 3️⃣ GRU (Gated Recurrent Unit)
- Simplified version of LSTM  
- Faster training with fewer parameters  
- Slightly lower accuracy compared to LSTM  

---

## 📈 Model Performance

| Model | RMSE | MAE | MAPE |
|------|------|-----|------|
| ARIMA | 1052.57 | 889.82 | 5.55% |
| **LSTM** | **882.33** | **634.34** | **4.04%** |
| GRU | 998.19 | 698.76 | 4.50% |

---

## 🏆 Best Model

### ✅ LSTM (Long Short-Term Memory)

LSTM outperformed all other models based on:

- Lowest RMSE → highest accuracy  
- Lowest MAE → minimal average error  
- Lowest MAPE → best percentage prediction  

---

## 📊 Forecast Comparison

- ARIMA captures overall trend but fails in short-term variations  
- LSTM closely follows actual generation values  
- GRU performs well but slightly less accurate than LSTM  

👉 LSTM provides the most reliable predictions for real-world applications  

---

## 🔑 Key Findings

- Power generation depends on both time and process variables  
- Coal quality plays a critical role in efficiency  
- Deep learning models significantly outperform traditional models  
- LSTM is best suited for complex industrial forecasting  

---

## 🚀 Applications

- Power plant load forecasting  
- Operational optimization  
- Auxiliary power reduction strategies  
- Decision support systems  
- AI-based plant performance monitoring  

---

## 🛠️ Technologies Used

- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Statsmodels (ARIMA)  
- TensorFlow / Keras (LSTM, GRU)  
- Scikit-learn  

---

## 📂 Project Structure
