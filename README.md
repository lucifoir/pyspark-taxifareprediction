# NYC Taxi Fare Prediction using PySpark

This project predicts **New York City taxi fares** using **Apache Spark MLlib** on the Kaggle dataset  
[`new-york-city-taxi-fare-prediction`](https://www.kaggle.com/c/new-york-city-taxi-fare-prediction).

---

## Best Model
**Gradient Boosted Trees (GBTRegressor)** — Test RMSE: **≈ 2.95**, R²: **0.88**

---

## Overview
Using large-scale trip data from **NYC Taxi**, this notebook demonstrates:

- Distributed data preprocessing and outlier filtering  
- Temporal feature extraction (`hour`, `day_of_week`, `month`)  
- Geospatial feature engineering using the **Haversine formula**  
- Model training and evaluation using:
  - Random Forest Regressor  
  - Gradient Boosted Trees (GBT)  
- Visualization of ride trends and fare distributions

---

## Frameworks
PySpark · Pandas · NumPy · Matplotlib · Seaborn · Kaggle API

---

## Dataset
[Kaggle — NYC Taxi Fare Prediction](https://www.kaggle.com/c/new-york-city-taxi-fare-prediction)  
Includes **55+ million** trip records with pickup/dropoff coordinates, timestamps, and fares.  
Only the `fare_amount` column is used as the prediction target.

---

## Contents
- `1_PySpark_TaxiFarePrediction.ipynb` — main notebook  
- `requirements.txt` — dependencies  
- `README.md` — project overview  
- `.gitignore` — ignored files for clean commits

---

## Key Workflow
1. **Spark Initialization** — set up Spark session and schema  
2. **Data Cleaning** — remove invalid fares, passenger counts, and coordinates  
3. **Feature Engineering** — add time-based and distance-based features  
4. **Model Training** — build and compare ML models  
5. **Evaluation** — measure performance via RMSE and R²  
6. **Visualization** — analyze hourly, daily, and monthly ride patterns  

---

## Insights
- Fares rise during **rush hours (7–9 AM, 4–7 PM)**.  
- Weekends show slightly higher average fares than weekdays.  
- GBT achieved the lowest RMSE and highest stability across partitions.  

---

© 2025 — Developed using PySpark & Python