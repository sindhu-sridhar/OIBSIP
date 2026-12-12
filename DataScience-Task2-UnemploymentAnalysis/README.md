# Unemployment Analysis in India

## Objective
Analyse unemployment data for Indian states to uncover regional and temporal trends, with a focus on the impact of the COVID-19 pandemic.

## Dataset
Unemployment in India (Kaggle), May 2019 to June 2020: 768 rows and 7 columns (Region, Date, Frequency, Estimated Unemployment Rate, Estimated Employed, Estimated Labour Participation Rate, Area). After cleaning, 740 valid records remain.

The dataset file is included in the `dataset/` folder.

## Tools Used
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## Project Workflow
1. Data loading, shape inspection and null value check
2. Data cleaning (28 empty rows removed, column names stripped, Date converted to datetime)
3. Region-wise average unemployment rates
4. Month-wise trends
5. Time-series line chart for Delhi, Haryana and Tamil Nadu
6. Top 10 states with the highest average unemployment
7. Correlation heatmap
8. Pre-COVID vs post-COVID comparison

## Key Findings
- **Highest unemployment:** Tripura (28.35%) and Haryana (26.28%), followed by Jharkhand, Bihar and Himachal Pradesh.
- **Lowest unemployment:** Meghalaya (4.80%), Odisha (5.66%) and Assam (6.43%).
- **COVID-19 impact:** Monthly average unemployment spiked to 23.64% in April and 16.65% in May, against about 9-11% in other months. The average rate rose from ** 9.51 %** before March 2020 to **17.77 %** after.
- **State comparison:** Tamil Nadu showed the sharpest jump, from roughly 1-6% to about 49% in April 2020.
- **Correlations:** Unemployment rate has a weak negative correlation with estimated employed (-0.22) and almost none with labour participation rate (0.003).

## Screenshots

### Average Unemployment Rate by Region
![Region-wise Unemployment](screenshots/01_region_wise_unemployment.png)

### Month-wise Average Unemployment Rate
![Month-wise Unemployment](screenshots/02_month_wise_unemployment.png)

### Unemployment Trends: Delhi, Haryana, Tamil Nadu
![Time Series](screenshots/03_time_series_three_states.png)

### Top 10 States by Average Unemployment
![Top 10 States](screenshots/04_top_10_states.png)

### Correlation Heatmap
![Correlation Heatmap](screenshots/05_correlation_heatmap.png)

### Pre-COVID vs Post-COVID
![Pre vs Post COVID](screenshots/06_pre_vs_post_covid.png)

### Data Cleaning Summary
![Cleaning Summary](screenshots/07_data_cleaning_summary.png)

## How to Run
1. Clone the repository
2. Install requirements: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open `Unemployment_Analysis.ipynb` and run all cells (the dataset is read from `dataset/Unemployment in India.csv`)

## Author
Sindhu S - Data Science Intern, Oasis Infobyte