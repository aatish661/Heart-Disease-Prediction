# Heart-Disease-Prediction
Heart disease risk prediction web app powered by a K-Nearest Neighbors (KNN) classifier with an interactive Streamlit frontend.

# Heart Disease Prediction (KNN + Streamlit)

An interactive machine learning web application that estimates heart disease risk using a **K-Nearest Neighbors (KNN)** classifier and a clean **Streamlit** user interface.

## Overview
Early screening relies on combining clinical indicators with accessible tools. This project trains a KNN model on tabular cardiovascular data, applies feature scaling, and exposes real-time predictions through a browser-based app where users can adjust patient attributes and inspect results immediately.

## Key Features
- **KNN Classification Pipeline:** Preprocessing, feature scaling (`StandardScaler`), and distance-based prediction.
- **Interactive Streamlit UI:** Form/slider inputs for clinical metrics with instant risk predictions and optional probability/neighbor context.
- **Model Evaluation:** Train/test split metrics (accuracy, precision, recall, F1-score, confusion matrix) and $K$-value tuning.
- **Reproducible Workflow:** Modular scripts or notebooks for data prep, training, serialization, and inference.

## Tech Stack
- **Language:** Python
- **ML & Data:** scikit-learn, pandas, NumPy
- **Frontend:** Streamlit
- **Model Persistence:** joblib / pickle

## Project Structure
```text
├── app.py                  # Streamlit frontend and inference logic
├── train.py                # Data preprocessing, KNN training, and evaluation
├── model/                  # Saved scaler and KNN model artifacts
├── data/                   # Dataset (or link/instructions if restricted)
├── requirements.txt
└── README.md
