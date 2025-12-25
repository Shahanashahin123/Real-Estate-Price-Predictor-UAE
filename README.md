# Real Estate Price Predictor (UAE Market)

## Project Overview
This project predicts studio apartment prices in the UAE using a Random Forest Regressor. 
It includes data cleaning, exploratory data analysis, feature engineering, and model evaluation.

## Dataset
- Source: UAE Real Estate Listings (2024)
- Focus: Studio apartments
- Features:
  - Bathrooms
  - Bedrooms
  - Location
  - Property type
  - Price (target)

## Exploratory Data Analysis
- Price distribution visualization
- Location-based price comparison
- Missing value handling and cleaning

## Machine Learning Model
- Algorithm: Random Forest Regressor
- Train-test split: 80/20
- Performance:
  - **R² Score: ~0.63**

## Results
- Captures location and property features effectively
- Predictions reasonably align with actual prices

## Tech Stack
- Python, Pandas, NumPy
- Scikit-learn
- Matplotlib, Seaborn

## Project Structure
data/        → Dataset
notebooks/   → Jupyter notebook
outputs/     → Model predictions

## Future Improvements
- Include property size (area) and amenities
- Try Gradient Boosting / XGBoost
- Build a Streamlit app for interactive predictions