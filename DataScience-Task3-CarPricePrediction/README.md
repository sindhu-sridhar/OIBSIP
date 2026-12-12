# Car Price Prediction Using Machine Learning

## Objective
Build a regression model that predicts the selling price of a used car from features such as brand, age, kilometers driven, fuel type, seller type, transmission and ownership.

## Dataset
**Car Details from CarDekho** (Kaggle): 4,340 listings with 8 columns (name, year, selling_price, km_driven, fuel, seller_type, transmission, owner).
After removing 763 duplicate rows, 3,577 records remain. There are no missing values.

The dataset file is included in this folder: `CAR DETAILS FROM CAR DEKHO.csv`.

## Tools Used
Python, pandas, NumPy, matplotlib, seaborn, scikit-learn, Jupyter Notebook

## Project Workflow
1. Data loading and inspection (shape, data types, descriptive statistics)
2. Data cleaning: duplicate removal, null check, categorical consistency check
3. Exploratory data analysis: price distribution, price vs fuel type, transmission and owner box plots, price vs year and kilometers driven, outlier analysis
4. Feature engineering: **car age** calculated from the year column, **brand** extracted from the car name (including a fix for "Land Rover")
5. One-Hot Encoding of categorical variables (7 features became 41)
6. Correlation heatmap including car age
7. 80/20 train/test split
8. Model training: Linear Regression, Random Forest Regressor and Gradient Boosting Regressor
9. Evaluation with MAE, RMSE and R² score
10. Feature importance chart for the best model

## Results

| Model | MAE (₹) | RMSE (₹) | R² Score |
|---|---|---|---|
| Linear Regression | 185,413.76 | 380,273.35 | 0.5511 |
| **Random Forest** | **158,970.51** | **368,858.98** | **0.5776** |
| Gradient Boosting | 158,211.82 | 378,633.25 | 0.5550 |

**Best model:** Random Forest (highest R² and lowest RMSE).

## Key Findings
- The three most important features for predicting price are **transmission (manual)** (24.4%), **car age** (22.3%) and **kilometers driven** (14.1%).
- Automatic cars have a much higher median price than manual cars (₹8.55 lakh vs ₹3.25 lakh).
- Older cars and cars with more previous owners sell for less; premium brands (Land Rover, Volvo, Mercedes-Benz, BMW, Audi) command the highest prices.
- The model underestimates very expensive cars because luxury cars are rare in the data.
- An R² of 0.58 is moderate: details such as car variant, condition and location are not in the dataset.

## Screenshots

### Data Cleaning Summary
![Data Cleaning Summary](screenshots/01_data_cleaning_summary.png)

### Distribution of Selling Prices
![Price Distribution](screenshots/02_price_distribution.png)

### Selling Price by Fuel Type
![Price by Fuel Type](screenshots/03_price_by_fuel_type.png)

### Selling Price by Transmission Type
![Price by Transmission](screenshots/04_price_by_transmission.png)

### Selling Price by Owner Type
![Price by Owner](screenshots/05_price_by_owner.png)

### Car Age vs Selling Price
![Car Age vs Price](screenshots/06_car_age_vs_price.png)

### Correlation Heatmap
![Correlation Heatmap](screenshots/07_correlation_heatmap.png)

### Model Comparison
![Model Comparison](screenshots/08_model_comparison.png)

### Actual vs Predicted Prices
![Actual vs Predicted](screenshots/09_actual_vs_predicted.png)

### Feature Importance (Random Forest)
![Feature Importance](screenshots/10_feature_importance.png)

## How to Run
1. Clone the repository
2. Install the requirements: `pip install -r requirements.txt`
3. Open `Used_Car_Price_Analysis.ipynb` and run all cells

The notebook saves the trained model as `car_price_model.pkl` (about 23 MB). This file is generated when the notebook runs and is excluded from the repository through `.gitignore`.

## Author
[Your Name] - Data Science Intern, Oasis Infobyte
