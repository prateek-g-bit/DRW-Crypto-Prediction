# 🪙 Crypto Price Movement Prediction — DRW Competition

## 📌 Overview  
This project builds a machine learning pipeline to predict **future price movements of cryptocurrencies** using **minute-level historical data**.  
It was developed for the **DRW Crypto Prediction** challenge and applies **time series feature engineering and machine learning models**.

---

## 📂 Dataset  
Due to large size, the train & test datasets are hosted externally.

🔗 **[Download Dataset (Train & Test)](https://drive.google.com/drive/u/0/folders/1qlvptJJ5l8X3OjtDOaa0PO2VCEX-VUZs)**

> Place the downloaded files into a local `data/` folder before running the notebook.

---

## ⚙️ Methods Used

### 🧹 Data Preparation
- Loaded historical crypto market data (OHLCV: Open, High, Low, Close, Volume)
- Sorted and grouped by asset and timestamp
- Handled missing timestamps and aligned feature columns
- Created rolling-window statistical features (rolling mean, rolling std, rolling min/max, etc.)

### ⚒️ Feature Engineering
- Computed **returns** and **log returns**
- Derived technical indicators (e.g. moving averages, momentum, Bollinger Bands, RSI)
- Created lag features of past prices/volumes
- Normalized/scaled features to stabilize model training

### 🤖 Modelling
- Framed as a **supervised time-series forecasting** task (predict next-step price movement/value)
- Used:
  - **Tree-based ensemble models** — LightGBM, XGBoost, CatBoost
  - **GRU-based recurrent neural networks** — to capture temporal dependencies in sequential data
- Hyperparameter tuning using **Optuna**

### 📊 Evaluation
- Used **time-based train/validation split** to avoid data leakage
- Evaluated using:
  - **Classification metrics:** Accuracy, F1-score (for price direction)
  - **Regression metrics:** MSE, RMSE (for price/value forecasting)
- Visualized performance with:
  - Learning curves  
  - Feature importance plots  
  - Actual vs predicted plots

---

## 📁 Repository Structure
```plaintext
.
├── DRW Crypto prediction.ipynb   # Full model pipeline
├── data/                         # Place train/test datasets here
└── README.md                     # This file
```
---

---

## 📌 Key Takeaways
- Time-based split is essential to avoid look-ahead bias in financial time series
- Rolling window and lag-based features improve predictive performance
- Ensemble models + GRU networks combine stable pattern learning with temporal dependency modelling
- Hosting large datasets externally (e.g., Google Drive) keeps the repo lightweight



