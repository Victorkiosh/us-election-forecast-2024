# 🇺🇸 Forecasting U.S. 2024 General Election Polling Using Time Series Models

This project forecasts party-level support for the **2024 U.S. general election** using historical polling data and time series modeling techniques. It leverages trendline data from [FiveThirtyEight](https://projects.fivethirtyeight.com/generic-ballot-data/) to determine which party — **Democrats or Republicans** — is projected to lead in public support leading up to the November 2024 election.

---

## 🎯 Objective

To develop a data-driven time series forecasting model that can:
- Estimate weekly support levels for Democrats and Republicans in 2024.
- Evaluate which party is likely to lead in public opinion heading into the election.
- Quantify the forecast accuracy and interpret real-world implications.

---

## 🗂️ Dataset Description

The analysis is based on two cleaned trendline datasets:

| File                             | Description |
|----------------------------------|-------------|
| `generic_topline_historical.csv` | Weekly support trends from **1996 to 2016** |
| `generic_ballot_averages.csv`    | Weekly support trends from **2017 to 2024** |

After inspecting and merging the two files, a continuous weekly time series from **1996 to November 5, 2024** was created.

---

## 🔬 Methodology

We followed the **Box-Jenkins time series modeling framework**, including:

### 1. **Data Preprocessing**
- Cleaned, merged, and resampled to a weekly frequency
- Handled missing values and ensured datetime continuity

### 2. **Stationarity Testing**
- Augmented Dickey-Fuller test applied to both party series

### 3. **Modeling Approaches**
- **ARIMA (non-seasonal)**: Baseline modeling
- **SARIMA (seasonal)**: Captured yearly polling cycles using 52-week seasonal lag

### 4. **Forecast Evaluation**
- Out-of-sample forecasts from **January to November 2024**
- Compared predictions with actual 2024 polling data
- Evaluated using **MAE** and **RMSE**

---

## 📈 Key Findings

| Metric         | Democrats | Republicans |
|----------------|-----------|-------------|
| **MAE (SARIMA)**  | 0.236     | 0.224       |
| **RMSE (SARIMA)** | 0.296     | 0.324       |

The SARIMA model showed excellent performance, with forecast errors below **0.35 percentage points** for both parties.

---

## 🧮 Forecasted Lead Analysis (2024)

By subtracting Republican support from Democratic support in the forecast window:

- **Average Lead**: +0.50% (Democrats)
- **Range**: -1.26% to +2.75%

📌 **Interpretation**: Democrats are projected to maintain a **slight but consistent lead** in national support throughout the 2024 campaign season. However, the margin is small, and confidence intervals suggest a **competitive race**.

---

## 🧪 Visuals Included

The following plots are included in the `visuals/` folder:

- Forecast trends for both parties (SARIMA)
- Forecasted lead margin (Democrats – Republicans)
- Residual diagnostics plots for SARIMA models
- ACF/PACF plots (model selection step)

---

## 💻 Folder Structure
```
us-election-forecast-2024/
├── data/
│   ├── generic_ballot_averages.csv
│   ├── generic_topline_historical.csv
│
├── notebook/
│   └── us_election_forecast_2024.ipynb
│
├── visuals/
│   ├── forecast_overlay_sarima.png
│   ├── forecasted_lead_margin.png
│   ├── sarima_diagnostics_dem.png
│   ├── sarima_diagnostics_rep.png
│
├── README.md
```

---

## 📜 Disclaimer

This analysis is based solely on publicly available polling data and is intended for educational and exploratory purposes. It does not account for voter turnout, state-level variation, or real-world campaign events.

---

## 📬 Author

**Victor Kioko Mutua**  
📧 kiokovictor78@gmail.com  
🌍 [GitHub Profile](https://github.com/Victorkiosh)  
🔗 [LinkedIn](https://www.linkedin.com/in/mutuavictor)
