<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/S%C3%A9ries-Temporais-e-Previs%C3%A3o">Português</a></p>

*What was known when the forecast was issued?*

## Reconstruct the information set

A store orders stock each Monday for the following two weeks. Define the target as total units requested over the next two weeks, the forecast origin as the order deadline and the horizon as two weeks. Sales may understate demand during a stockout. Record which promotions were scheduled by the deadline and which were announced later.

## Read the series before fitting

Seasonality is a pattern that recurs at a regular interval. To investigate a weekly cycle in daily orders, compare Mondays across weeks.

Plot the observations in time order and compare like seasons. A decomposition separates trend, recurring patterns and a remainder. A centered smoother uses future observations, so computing it on the entire series before splitting can leak information. Weak stationarity requires a constant mean and finite covariance that depends only on lag.

<a id="rolling-origin"></a>

## Backtest at the decision horizon

In a rolling origin evaluation, advance the information cutoff and keep the forecast horizon fixed. Here each Monday starts a new two-week forecast.

For each Monday origin $t$, fit the model using only data available by the order deadline. Issue both weekly forecasts at that point. Compare the prediction for $t+h$ with the eventual observation. Move forward one period and repeat. Use the last known value or the corresponding season of the previous cycle as a baseline.

$$
e_{t,h}=y_{t+h}-\hat y_{t+h\mid t}
$$

For two weeks of stock, use both forecasts issued at the same origin. If the weekly errors are +8 and −3 units, demand exceeds the forecast by 5 units over the full period.

$$
E_{t,2}=\sum_{j=1}^{2}\left(y_{t+j}-\hat{y}_{t+j\mid t}\right)=e_{t,1}+e_{t,2}
$$

For three synthetic origins, total two-week demand is 100, 120 and 90. Forecasts of 95, 130 and 85 give signed errors of 5, −10 and 5. Their mean is zero, yet mean absolute error is 6.67 units. A baseline with absolute errors of 7, 8 and 9 averages 8 units. Three origins illustrate the calculation but provide little evidence of stable superiority.

## Check what remains

Inspect residual autocorrelation and prediction interval coverage by horizon. Overlapping horizons can create correlated errors. If understocking costs more than overstocking, compare decision costs alongside absolute errors.

## Related articles

[Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization) · [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) · [Machine Learning Operations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations)

## Study materials

- **Technical guide** · [04_analise_de_series_temporais.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/04_analise_de_series_temporais.pdf)
- **Practice notebook** · [04_analise_de_series_temporais.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/04_analise_de_series_temporais.ipynb)

## References

- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [The forecaster’s toolbox](https://otexts.com/fpp3/toolbox.html)

[↑ Back to top](#wiki-top)
