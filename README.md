# Smart Retail Sales Forecasting Using Time Series Analysis

## Project Overview
This project focuses on analyzing historical retail sales data and forecasting future monthly sales using time-series analysis techniques. It uses Python to identify sales trends, seasonal patterns, and generate forecasts using ARIMA and SARIMA models.

## Objectives
- Analyze historical retail sales data.
- Perform data cleaning and preprocessing.
- Identify monthly sales trends and seasonal patterns.
- Apply ARIMA and SARIMA forecasting models.
- Evaluate model performance using error metrics.
- Forecast future retail sales.

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Statsmodels
- Jupyter Notebook

## Project Workflow
1. Load the Superstore sales dataset.
2. Clean and preprocess the data.
3. Convert order dates into monthly sales records.
4. Perform Exploratory Data Analysis (EDA).
5. Conduct seasonal decomposition and stationarity testing.
6. Implement ARIMA and SARIMA models.
7. Evaluate models using MAE, RMSE, and MAPE.
8. Generate monthly sales forecasts for 2018.

## Models Implemented
- **ARIMA:** AutoRegressive Integrated Moving Average.
- **SARIMA:** Seasonal AutoRegressive Integrated Moving Average.

## Evaluation Metrics
- MAE – Mean Absolute Error
- RMSE – Root Mean Squared Error
- MAPE – Mean Absolute Percentage Error

## Dataset
The project uses the Superstore sales dataset containing transaction details such as order dates, sales, quantity, category, and profit.

## How to Run
1. Clone or download this repository.
2. Install the required libraries:
   `pip install pandas numpy matplotlib statsmodels scikit-learn jupyter`
3. Place `Superstore.csv` in the project folder.
4. Open the Jupyter Notebook.
5. Run the cells sequentially.

## Outcome
The project provides practical experience in retail data analysis and time-series forecasting. The SARIMA model achieved lower forecasting errors than ARIMA on the 2017 test dataset and was used to generate monthly sales forecasts for 2018.

## Author
B.Tech – Computer Science and Engineering (Data Science)
