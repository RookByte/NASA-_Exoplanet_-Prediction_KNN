# NASA-_Exoplanet_-Prediction_KNN
Explore NASA Kepler exoplanet data and predict confirmed planets with machine learning.
=======
# NASA-Kepler-Exoplanet-Prediction_KNN
Explore NASA Kepler exoplanet data and predict confirmed planets with machine learning.
=======
# 🌌 NASA Kepler Exoplanet Prediction

This repository analyzes **NASA’s Kepler Exoplanet Search Results** and predicts whether a detected signal corresponds to a **CONFIRMED planet** or a **FALSE POSITIVE**.  

---

## 🔭 Overview

- Dataset from [NASA Kepler Exoplanet Search Results](https://www.kaggle.com/datasets/nasa/kepler-exoplanet-search-results)  
- **Data Cleaning & Preprocessing** 🌟  
- **Exploratory Data Analysis (EDA)** with scatter plots 📊  
- **Classification using K-Nearest Neighbors (KNN)** 🤖  
- **Dimensionality Reduction with PCA** for visualization 📉  

---

## 🪐 Dataset Features

| Feature | Description |
|---------|-------------|
| **koi_period** | Orbital period of the planet (days) |
| **koi_duration** | Transit duration (hours) |
| **koi_depth** | Transit depth (ppm) |
| **koi_prad** | Planet radius (Earth radii) |
| **koi_impact** | Transit impact parameter |
| **koi_srad** | Radius of the host star (Solar radii) |
| **koi_steff** | Effective temperature of host star (K) |
| **koi_kepmag** | Kepler magnitude |
| **koi_disposition** | Planet status (**CONFIRMED** / **FALSE POSITIVE**) |

---

## ⚙️ Method

1. Load the dataset and drop missing values.  
2. Select relevant features and **map CONFIRMED → 1, FALSE POSITIVE → 0**.  
3. Split the data into **training and testing sets**.  
4. Scale features using **StandardScaler**.  
5. Train a **KNN classifier** and evaluate with **accuracy, precision, recall, and F1-score**.  
6. Visualize the data in 2D using **PCA**.

## 📈 Results

- **Accuracy: ~82% ✅

- **Precision & Recall: Balanced between confirmed and false positive planets

- **PCA Visualization: Distinguishes clusters of CONFIRMED vs FALSE POSITIVE

