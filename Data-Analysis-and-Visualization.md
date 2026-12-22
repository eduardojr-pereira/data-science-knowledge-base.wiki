<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/An%C3%A1lise-e-Visualiza%C3%A7%C3%A3o-de-Dados">Português</a></p>

*Measurement, preparation and exploratory reasoning*

## Data lifecycle and measurement

Measurement scales determine how to interpret a zero. For a sales count, distinguish zero sales from a missing report.

The lifecycle connects question, acquisition, validation, transformation, analysis, communication and subsequent review. Each observation should have a defined unit, time reference, meaning and provenance. A data type describes representation, whereas a measurement scale defines which operations are meaningful: nominal categories support equality, ordinal categories support order, interval scales support differences, and ratio scales support meaningful ratios. An identifier stored as an integer is not automatically a quantitative measurement.

Check keys, units, domains, duplicates, time order and missingness before modeling. Repeated records may be valid repeated measurements, not errors. Let Y denote the complete data and R the observation pattern (1 for observed, 0 for missing). For each possible pattern r, Y_obs(r) denotes the corresponding observed components and Y_mis(r) the missing components. MCAR requires the probability of each pattern to be independent of the complete data Y. MAR permits dependence on Y_obs(r), but not on Y_mis(r) once Y_obs(r) is fixed, for each pattern r. MNAR means that this MAR condition fails. The corresponding factorization for MAR is

$$
P(R=r\mid Y=y)=P(R=r\mid Y_{\mathrm{obs}(r)}=y_{\mathrm{obs}(r)})
$$

**Where:**

- $R=r$: observed-entry pattern.
- $Y=y$: all values, including missing ones.
- $\mathrm{obs}(r)$: indices observed under pattern r.
- $P$: probability operator.
- $\mid$: conditioning on the expression to its right.

In a survey, loss of forms independent of all data could approximate MCAR. Nonresponse depending only on recorded age could satisfy MAR if age accounts for all response dependence. Withholding income because of its unreported value, even after conditioning on observed information, would be MNAR. These are hypothetical mechanisms, not classifications inferred from the observed sample. MAR versus MNAR cannot generally be established from observed data alone. Use subject-matter knowledge and sensitivity analysis. Fit learned transformations only on the relevant training partition for predictive work; the validity of imputation for inference also depends on the missingness assumptions and analysis model. Suppose eight of ten intended responses have a mean of 100. If the two missing values average 60 or 140, the complete-data mean would be 92 or 108, respectively. These scenarios quantify sensitivity; they do not identify the missingness mechanism.

## Exploratory analysis and visual encoding

EDA examines distributions, unusual observations, relationships, subgroups and temporal structure. Histograms depend on bin definitions; box plots summarize distributional features but can conceal multimodality; scatter plots show joint structure but overplotting may hide density. A line connects ordered observations and should not imply meaningful continuity across unordered categories. Compare like denominators and scales, show units and sample sizes, use position or length for precise quantitative comparisons and color as complementary encoding. Color alone should not carry essential distinctions. Uncertainty and missing data belong in the visual explanation when relevant.

Correlation summarizes association under its definition. Pearson correlation measures linear association, can be distorted by outliers and is undefined for constant variables. Rank correlation captures monotone association. Neither establishes causation. Inspect stratified relationships and residuals rather than interpreting a single coefficient in isolation.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/petal-scatter.en.svg" alt="Iris petal width versus length by species" width="720">
</p>

*Figure 1 — Setosa forms a distinct group. Versicolor and virginica overlap in these two measurements.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/petal_scatter.json).

## Temporal structure and forecasting

Time series have an ordered index; observations may be dependent across lags. A weakly stationary process has constant mean and variance and autocovariance depending only on lag. Trends, seasonal patterns and structural breaks may violate stationarity. Decomposition separates components under a chosen additive or multiplicative representation, not a uniquely identified physical mechanism. Autocorrelation measures association across lags; smoothing and differencing change the signal and may lose information. Define the forecast horizon and information available at each forecast origin. Compare with naive or seasonal-naive baselines and evaluate sequentially; random row-wise splitting may leak future information. Report forecast uncertainty and distinguish an unexpected observation from evidence of a structural break.

## Worked example: denominator choice

A hypothetical service records 20 failures in 100 operations during period A and 30 in 300 during period B. Counts increase by 50%, but failure rates fall from 20% to 10%. The correct overall rate is 50/400=12.5%, not the unweighted mean of period rates (15%). The appropriate chart depends on the question: counts for workload, rates for operation-level risk. Neither comparison establishes the cause of the change; differences in operation mix or reporting may explain it.

## Choose the visual comparison

Branch A received 12 complaints for 100 orders and B received 30 for 1,000. Which branch needs more staff if each complaint takes the same time? Draw bars starting at zero for the counts. Then plot complaints per 100 orders as dots and label each sample size. B has the larger workload, while A records 12 complaints per 100 orders against 3 at B. Explain why the ranking reverses.

Continue with [Time Series and Forecasting](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Time-Series-and-Forecasting).

## Related articles

- [Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases)
- [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)

## Study materials

- **Technical guide** · [01_analise_exploratoria_de_dados.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/01_analise_exploratoria_de_dados.pdf)
- **Practice notebook** · [01_analise_exploratoria_de_dados.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/01_analise_exploratoria_de_dados.ipynb)

## References

- Munzner, T. (2014). *Visualization Analysis and Design*. CRC Press. [cs.ubc.ca](https://www.cs.ubc.ca/~tmm/vadbook/)
- Little, R. J. A.; Rubin, D. B. (2019). *Statistical Analysis with Missing Data*. 3rd ed. Wiley. [DOI](https://doi.org/10.1002/9781119482260)
- NIST/SEMATECH. *Engineering Statistics Handbook*. [nist.gov](https://www.nist.gov/programs-projects/nistsematech-engineering-statistics-handbook)
- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [otexts.com](https://otexts.com/fpp3/)

[↑ Back to top](#wiki-top)
