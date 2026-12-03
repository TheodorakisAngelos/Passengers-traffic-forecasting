# Athens International Airport Passenger Traffic Forecasting

## Executive Summary

## Project Overview

|  |  |
|--------|--------|
| Forecast Horizon | Oct 2026 - Sep 2027 |
| Dataset | Monthly Passenger Traffic (Jan 2019- Sep 2026) |
| Airport | Athens International Airport (AIA) |
| Models Evaluated | Holt-Winters, SARIMA |
| Benchmark | Baseline Forecast (Previous Year's Same Month) |
| Final Holt-Winters Specification | Multiplicative Seasonality, No Trend |
| Final SARIMA Specification | SARIMA(1,1,0)(1,1,0,12) |
| Forecast Training Data | Jan 2019 - Sep 2026 |

## Objective

The objective of this project is to forecast monthly passenger traffic at Athens International Airport (AIA) for the period October 2026 to September 2027, using historical monthly data from January 2019 to September 2026.

Passenger traffic forecasts play a critical role in airport management, supporting decisions related to capacity planning, resource allocation, staffing requirements and overall operational efficiency.

## Exploratory Analysis
We begin by visualizing the available monthly passenger traffic data. 

#### <h3 align="center">Historical AIA Passenger Traffic</h3>
<p align="center">
  <img src="images/AIA_Monthly_Passengers.png" width="2000" height="1600">
</p>

Several key patterns emerge from the data:
- Strong seasonality is present throughout the series.
- Passenger traffic follows an overall upward trend.
- Demand is lower during the winter months and peaks during the summer tourist season.

These observations are consistent with the seasonality expected from the tourism-driven market of Greece.

## Analytical Approach

Two time-series forecasting methods were evaluated: **Holt-Winters Exponential Smoothing** and **Seasonal ARIMA (SARIMA)**. 

A simple baseline forecast was used for comparison, assuming that each month would have the same passenger volume as the corresponding month of the previous year.

For the Holt-Winters model, multiple historical training windows were evaluated to determine which training period produced the most reliable forecasts. Starting the training window in 2019 produced the strongest overall performance and was therefore selected for model development.

The same training period was then used for SARIMA, allowing a direct comparison between the two forecasting approaches.

Model performance was evaluated using Mean Absolute Percentage Error (MAPE), a metric that measures how close forecasts are to actual passenger volumes. The final model was selected based on its ability to produce more accurate forecasts than the baseline approach.

## Holt-Winters Forecast

Several Holt-Winters model variations were tested. Although some versions included a trend component, this did not consistently improve forecast accuracy. The best-performing model was the version without a trend component, which delivered more accurate forecasts than both the alternative Holt-Winters specifications and the baseline forecast.

<p align="center">
  <img src="images/HW_forecast_using_best_window_(2019+)_no_trend.png" width="1000" height="1000">
</p>

## Why SARIMA Was Considered

Although the final Holt-Winters model outperformed the baseline forecast, residual diagnostics revealed significant autocorrelation in the forecast errors. This indicated that some temporal dependencies present in the passenger traffic series had not been fully captured by the model.

To investigate whether these remaining dependencies could be better explained, several SARIMA specifications were evaluated. By explicitly modelling autocorrelation, SARIMA has the ability to capture patterns that may remain unexplained by Holt-Winters.

---

### Model Comparison

The final SARIMA model was then compared with the final Holt-Winters model and the baseline forecast on the 2025 test period. The results are shown below.

| Model | Forecasting error (MAPE) |
|---------|---------:|
| Seasonal Naive | 6.84% |
| Holt-Winters | 4.96% |
| SARIMA(1,1,0)(1,1,0,12) | 3.40% |

SARIMA achieved the lowest forecasting error on the 2025 test period, reducing MAPE by approximately 31% relative to Holt-Winters and by 50% relative to the baseline forecast.

In addition, diagnostic tests confirmed that no significant autocorrelation remained in the residuals, indicating that SARIMA successfully captured temporal patterns that had not been fully explained by the Holt-Winters model.

---

## Final SARIMA Forecast

The selected SARIMA(1,1,0)(1,1,0,12) model was fitted using all available historical data to produce the final 12-month forecast.

<p align="center">
  <img src="images/SARIMA_pax_forecast_with_CI.png" width="1000" height="1000">
</p>

Passenger traffic is expected to retain its strong seasonal pattern, with volumes peaking during the summer of 2027. August 2027 is forecast to exceed 4.1 million passengers, while year-over-year growth is estimated at approximately 2%–5% across most forecast months.

### Forecast Comparison: SARIMA vs Holt-Winters

Finally, the table below compares the passenger traffic forecasts produced by the two final forecasting models.

| Month | SARIMA Forecast | Holt-Winters Forecast |
|---------|---------------:|---------------------:|
| Oct 2026 | 3,253,803 | 3,261,800 |
| Nov 2026 | 2,438,702 | 2,430,990 |
| Dec 2026 | 2,394,066 | 2,372,065 |
| Jan 2027 | 2,082,173 | 2,034,746 |
| Feb 2027 | 2,048,996 | 1,987,963 |
| Mar 2027 | 2,417,049 | 2,328,518 |
| Apr 2027 | 2,864,255 | 2,787,266 |
| May 2027 | 3,317,210 | 3,267,870 |
| Jun 2027 | 3,631,584 | 3,575,043 |
| Jul 2027 | 4,014,003 | 3,964,339 |
| Aug 2027 | 4,119,251 | 4,037,069 |
| Sep 2027 | 3,698,420 | 3,581,466 |

Although both models produced very similar forecasts, SARIMA consistently projected slightly higher passenger volumes. 

As discussed previously, SARIMA was selected as the preferred forecasting approach based on its superior validation performance (MAPE: 3.40% vs 4.96%) and its ability to capture temporal dependencies that remained unexplained by the Holt-Winters model.

Future actual passenger traffic data will provide an opportunity to evaluate how well these forecasts perform in practice and to compare forecasted values against actual passenger traffic.

## Limitations

This analysis is based exclusively on historical passenger traffic data. As a result, the forecasts do not explicitly incorporate external demand drivers such as economic growth, tourism demand, airline capacity, route development and fuel prices.

For longer forecasting horizons, incorporating these factors could further improve forecast accuracy.
