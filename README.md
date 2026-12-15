# Seoul Bike-Sharing Demand Analysis & Forecasting

An end-to-end analytics project combining **Python, Machine Learning and Power BI** to analyse hourly bike-sharing demand in Seoul, identify demand patterns, and forecast rental volumes.

## Project Overview

Bike-sharing systems need to anticipate demand to ensure bicycle availability during periods of high usage. This project analyses historical rental data alongside weather and calendar variables to understand demand patterns and develop an hourly demand forecasting model.

The project covers data exploration, feature engineering, machine learning model development and an interactive Power BI dashboard.

## Key Results

| Metric | Result |
|---|---:|
| Dataset observations | 8,760 hourly records |
| Random Forest Test MAE | 73.84 rentals/hour |
| Random Forest Test RMSE | 112.44 rentals/hour |
| Random Forest Test R² | 0.9581 |
| Improvement over previous-hour baseline MAE | 66.2% |

The Random Forest model achieved a test MAE of 73.84 rentals per hour, compared with 218.17 for the previous-hour naive baseline.

## Dashboard Preview

The Power BI report contains three pages:

### 1. Executive Overview

![Executive Overview](reports/dashboard_screenshots/Executive%20Overview.png)

Explores overall rental demand, monthly and seasonal trends, hourly demand patterns, and weekday versus weekend behaviour.

### 2. Demand Drivers Analysis

![Demand Analysis](reports/dashboard_screenshots/Demand%20Analysis.png)

Examines how temperature, rainfall, humidity, snowfall and holidays are associated with bike rental demand.

### 3. Forecast Performance & Model Insights

![Forecast Performance](reports/dashboard_screenshots/Forecast%20Performance.png)

Compares actual and predicted rentals, evaluates model errors, benchmarks validation and test performance, and presents permutation-based feature importance.

## Technical Approach

### 1. Data Exploration

- Examined 8,760 hourly observations covering December 2017 to November 2018.
- Assessed data quality, distributions and relationships between rental demand, weather and calendar variables.
- Analysed hourly, seasonal, monthly and day-of-week demand patterns.
- Examined demand differences across temperature, rainfall, humidity and snowfall conditions.

### 2. Feature Engineering

Created features to capture temporal and demand-related patterns:

- Calendar features: day of week, month, weekends and holidays.
- Cyclical features: sine and cosine transformations of hour, month and day of week.
- Weather-derived features: temperature range, temperature-humidity interaction, rainfall and snowfall indicators.
- Lag features: previous-hour, previous-day and previous-week demand.
- Rolling features: short-term and 24-hour rolling demand averages.

Lagged and rolling demand features were constructed using past observations to avoid incorporating the current target value.

### 3. Model Development

Developed and evaluated forecasting models using a chronological train-validation-test split.

Models evaluated:
- Naive previous-hour baseline
- Naive previous-day baseline
- Linear Regression
- Random Forest Regressor

**Final model: Random Forest Regressor**

| Model | Dataset | MAE | RMSE | R² |
|---|---|---:|---:|---:|
| Naive – Previous Hour | Validation | 238.12 | 337.53 | 0.7423 |
| Naive – Previous Day | Validation | 369.73 | 596.80 | 0.1943 |
| Linear Regression | Validation | 187.39 | 275.32 | 0.8285 |
| Random Forest | Validation | 100.57 | 168.91 | 0.9355 |
| Naive – Previous Hour | Test | 218.17 | 318.08 | 0.6650 |
| Random Forest | Test | 73.84 | 112.44 | 0.9581 |

The Random Forest model was evaluated using MAE, RMSE and R². Permutation importance was used to examine the contribution of individual features to predictive performance.

## Key Analytical Observations

- Demand was highest during summer and lowest during winter in the observed period.
- Hourly demand showed prominent morning and evening peaks, with the evening peak around 6 PM.
- Higher temperatures were generally associated with higher average rental demand.
- Rental demand was lower during rainy conditions than during hours without rainfall.
- Lagged demand features, particularly previous-hour demand, were important predictors in the Random Forest model.

These are patterns observed in the dataset and should not be interpreted as evidence of causation.

## Repository Structure

```text
seoul-bike-sharing-demand-forecasting/
│
├── data/
│   ├── raw/
│   │   └── SeoulBikeData.csv
│   ├── processed/
│   │   └── test_predictions.csv
│   └── powerbi/
│       ├── 01_Bike_Demand_Analysis.csv
│       ├── 02_Model_Predictions.csv
│       ├── 03_Model_Performance.csv
│       └── 04_Feature_Importance.csv
│
├── notebooks/
│   ├── 01_Data_Exploration.ipynb
│   ├── 02_Feature_Engineering.ipynb
│   └── 03_Model_Development.ipynb
│
├── powerbi/
│   └── bike_share.pbix
│
├── reports/
│   └── dashboard_screenshots/
│
├── requirements.txt
├── .gitignore
└── README.md
```

## Tools & Technologies

- **Programming:** Python
- **Data Analysis:** Pandas, NumPy
- **Visualisation:** Matplotlib, Seaborn
- **Machine Learning:** Scikit-learn, Random Forest, Linear Regression
- **Business Intelligence:** Microsoft Power BI
- **Development Environment:** VS Code, Jupyter Notebook
- **Version Control:** Git, GitHub

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Rudran21/seoul-bike-sharing-demand-forecasting.git
cd seoul-bike-sharing-demand-forecasting
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv
```

Windows PowerShell:

```powershell
.\venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Run the notebooks

Open the notebooks in Jupyter Notebook or VS Code and execute them in sequence:

1. `01_Data_Exploration.ipynb`
2. `02_Feature_Engineering.ipynb`
3. `03_Model_Development.ipynb`

### 5. Explore the Power BI dashboard

Open `powerbi/bike_share.pbix` using Microsoft Power BI Desktop.

## Dataset

The project uses the **Seoul Bike Sharing Demand** dataset from the UCI Machine Learning Repository.

The dataset contains hourly public bicycle rental counts, weather information and calendar attributes.

- Source: [UCI Machine Learning Repository – Seoul Bike Sharing Demand](https://archive.ics.uci.edu/dataset/560/seoul%2Bbike%2Bsharing%2Bdemand)
- DOI: [10.24432/C5F62R](https://doi.org/10.24432/C5F62R)
- License: [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/)

**Dataset citation:**

Easwaramoorthy, S. (2020). *Seoul Bike Sharing Demand* [Dataset]. UCI Machine Learning Repository. https://doi.org/10.24432/C5F62R.

## Limitations

- The dataset covers one year of observations, limiting the ability to assess recurring year-on-year patterns.
- Forecasting uses a rolling one-hour-ahead setup, where the previous-hour demand is available as an input.
- Performance on this historical test period does not guarantee equivalent performance on future or unseen operating conditions.
- Feature importance indicates predictive contribution within the fitted model, not causal relationships.

## Author

Rudran Mandurkar

[GitHub Profile](https://github.com/Rudran21)