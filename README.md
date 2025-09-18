# 🏡 Predicting Airbnb Listing Prices in New York City

This project leverages machine learning to **predict Airbnb listing prices** for New York City using over **102,600 listings**.  


## 📌 Overview
The project helps Airbnb hosts set competitive prices by:
- Cleaning and preprocessing raw Airbnb data
- Performing EDA to identify trends (popular neighborhoods, price distributions)
- Building and comparing multiple models: Linear Regression, Ridge, Lasso, Random Forest, and Neural Network
- Identifying the most accurate model for price prediction (Random Forest Regressor, R² ≈ **0.997**)



## 📌 Problem Statement
The homestay market thrives on competitive pricing. Overpricing reduces bookings, while underpricing lowers returns.  
Our objectives were to:
1. **Predict the price** of each listing based on key features  
2. **Detect overpriced or underpriced listings** to help hosts optimize pricing



## 🧹 Data Cleaning & Preprocessing

We used the NYC Airbnb dataset (102,600 rows, 25 features) from Kaggle.  
Key preprocessing steps:

- **Handling Missing Values**  
  - Imputed numerical columns (e.g., `reviews_per_month`, `availability_365`) with mean/median values  
  - Forward-filled missing `last_review` dates and adjusted gaps

- **Removing Duplicates**  
  - Ensured dataset integrity by dropping duplicate rows

- **Encoding Categorical Variables**  
  - Converted categories to numeric values (e.g., `host_identity_verified`, `cancellation_policy`, `room_type`, `neighbourhood_group`)

- **Feature Selection**  
  - Retained key predictors: host verification, neighborhood group, booking/cancellation flags, construction year, minimum nights, reviews, availability, etc.

- **Normalization/Scaling**  
  - Applied `RobustScaler` to reduce the influence of outliers



## 🔎 Exploratory Data Analysis (EDA)

We conducted EDA to uncover trends and patterns:

### 🏙️ Neighborhood & Listings
- **Most Listings:** Manhattan (42.9k) and Brooklyn (41k)
- **Fewest Listings:** Staten Island (~933)

### 💲 Price Trends
- Prices showed **minimal variation across neighborhoods**, suggesting price parity city-wide
- **Shared rooms** surprisingly had the **highest average price ($651)**, followed by hotel rooms ($643)

### 📅 Availability
- **48.9% of listings** were available for **0–3 months**, indicating short-term rentals dominate

### 🏷️ Service Fees
- Average service fee ≈ **$125**, consistent across neighborhoods

### ⭐ Reviews & Ratings
- Average review rating ≈ **3.3/5**
- Staten Island slightly higher at **3.4**



## 🤖 Machine Learning Models

We implemented and compared **five models**:

| Model                | R² Score | MSE   | MAE |
|---------------------|---------|------|------|
| Linear Regression   | 0.987  | 1369 | ~5.0 |
| Ridge Regression    | 0.987  | 1369 | ~5.0 |
| Lasso Regression    | 0.987  | 1369 | ~5.0 |
| Random Forest       | **0.997** | **278** | **1.88** |
| Feedforward Neural Network | 0.997  | 1228 | ~4.4 |

### 🏆 Best Model: **Random Forest Regressor**
- Tuned with 300 trees and max depth = 10 (using Grid Search)
- Delivered **highest R² (0.997)** and **lowest prediction error**
- Feature importance analysis revealed key drivers of price (availability, reviews, neighborhood group)


## 📊 Key Insights
- Manhattan and Brooklyn dominate the Airbnb market in NYC
- Service fees are standardized, averaging $125
- Short-term availability is the most common pattern
- Random Forest is the most effective model for price prediction, achieving near-perfect accuracy
