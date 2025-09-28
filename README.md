# 🚗 Car Price Depreciation Prediction (ML)

This project predicts **current car prices** and estimates their **depreciation over the next 5 years** using machine learning regression models.  

---

##  Overview
Cars naturally lose value over time due to **age, mileage, and usage patterns**.  
This project:  
- Estimates today’s car price from its specifications.  
- Simulates its value 5 years into the future.  
- Calculates **absolute depreciation (currency)** and **percentage depreciation**.  

---

##  Features
- **Data preprocessing & feature engineering**:
  - `CAR_AGE`, `MILEAGE_PER_YEAR`, `FUEL_EFFICIENCY`
- **Modeling**:
  - Baseline: `RandomForestRegressor`
  - Validation results: R² ≈ **0.95**, RMSE ≈ **2,300**
- **Depreciation metrics**:
  - Absolute depreciation (`avg_depr_abs`)
  - Percentage depreciation (`avg_depr_pct`)
- **Custom car prediction function**
- **Visualizations**:
  - Depreciation distribution
  - Top depreciating car models

---

##  Dataset
- Source: multiple car datasets (Audi, BMW, Ford, Mercedes, Opel, Skoda, Toyota, VW)  
- Size: ~94,000 records, 10+ features  
- Example features: `year`, `price`, `mileage`, `fuelType`, `transmission`, `engineSize`, `mpg`, `tax`, `brand`, `model`

---

##  Methodology
1. **EDA**: distributions, correlations, categorical analysis  
2. **Feature Engineering**: car age, mileage per year, fuel efficiency  
3. **Model Training**: train/test split + RandomForestRegressor  
4. **Simulation**: future prediction with `CAR_AGE+5` and mileage growth  
5. **Evaluation**: RMSE, R² metrics  

---

