# Used Car Price Analysis

## Overview
This project analyzes a dataset of used cars to identify the key factors that influence vehicle prices. The goal is to support used car dealers in making better inventory and pricing decisions.

## Business Problem
Used car dealers need to understand what drives vehicle prices in order to optimize their inventory and maximize profitability.

## Data
The dataset contains information about used car listings, including:
- price
- year
- manufacturer
- condition
- fuel type
- odometer
- transmission
- vehicle type
- title status

## Methodology
This project follows the CRISP-DM framework:
1. Business Understanding  
2. Data Understanding  
3. Data Preparation  
4. Data Visualization  
5. Modeling  
6. Evaluation  
7. Deployment  

## Models Used
- Linear Regression  
- Ridge Regression  

## Evaluation Metrics
- Mean Absolute Error (MAE)  
- Root Mean Squared Error (RMSE)  
- R-squared (R²)  

## Key Findings
- Mileage and car age are the strongest predictors of price  
- Vehicles in better condition have higher resale value  
- Premium brands (e.g., Ferrari, Tesla) significantly increase vehicle prices  
- Newer cars with lower mileage are priced significantly higher  

The final model achieved an R-squared value of approximately **0.63**, indicating a moderate ability to explain price variation.

## Recommendations
Used car dealers should prioritize:
- Low mileage vehicles  
- Newer model years  
- Good or excellent condition  
- Vehicles from strong brands  
- Clean title vehicles  

These factors are associated with higher resale value and better profitability.

## How to Run
1. Open the notebook  
2. Run all cells  

## Project File
The full analysis is available in:
`pc_used_car_price_analysis.ipynb`
