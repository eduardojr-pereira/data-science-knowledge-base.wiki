<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aplica%C3%A7%C3%B5es-Pr%C3%A1ticas">Português</a></p>

*Independent illustrative studies and methodological choices*

## Economics and finance

Consider a synthetic credit-screening study. A lender wants to estimate the probability of an adverse outcome within a defined horizon. For which applicants can it observe that outcome? The unit is an application at decision time; inputs must be available at that time. A temporally later evaluation better reflects prospective use than a random split if policies and economic conditions evolve. The outcome is influenced by the selection of approved applicants, so outcomes observed only among approvals may not identify risk in all applicants. Calibration, expected decision cost and subgroup performance matter; a predictive association between income and the outcome does not establish the effect of raising income. This is a methodological example, not evidence about a real lender.

For wage analysis, define whether the target is a descriptive population contrast, a predictive conditional wage or a causal effect of schooling. The same covariates do not justify all three targets. Survey weights, employment selection and omitted confounders can matter. Avoid interpreting an adjusted wage coefficient as causal without identification assumptions.

## Health and social sciences

A hypothetical screening model predicts whether individuals require further assessment. Separate individuals rather than individual measurements across training and evaluation, and distinguish the development population from the target population. In a low-prevalence setting, a model may achieve high accuracy by predicting absence for everyone. Report sensitivity, specificity, predictive values, calibration and the consequences of follow-up; the model's use requires domain-specific independent validation.

In a hypothetical study of a public program, outcomes may differ because recipients were selected by need rather than by random allocation. A comparison of recipient and non-recipient means therefore need not identify the program effect. Specify eligibility, timing, comparison, possible confounding and interference. If identification assumptions cannot be defended, report a descriptive association with limitations rather than a causal claim.

## Industry and scientific research

In predictive maintenance, an event may occur after several correlated sensor readings from the same machine. Random row-wise splits can expose the model to the same machine or failure episode on both sides. Define forecast horizon, censoring, operational lead time and cost of false alarms. Compare with a simple threshold or persistence baseline; evaluate by machine and time as required by the deployment question.

In image-based research, a segmentation method may have similar overlap scores for two samples but fail near a scientifically important boundary in one. Validate at the correct experimental unit, quantify annotation variability and inspect error structure. For all cases, archive the question, data definitions, evaluation design, results, limitations and an independent route to validation. Examples in this article are synthetic reasoning exercises and do not report empirical performance.

## Investigate changes in average hourly pay

Suppose average hourly pay rises from 20 to 22 in a survey. Check the price basis and the definition of hours before computing growth. Then recompute the later mean using the earlier occupational shares. If the adjusted mean is 20.5, the observed 10% increase shrinks to 2.5% under fixed composition. This synthetic decomposition depends on the reference weights and cannot identify the effect of switching occupations.

For example, consider two occupations with initial hourly pay of 15 and 25 and equal shares of 50%. Later pay is 15.5 and 25.5, with shares of 35% and 65%. The initial mean is 20, the later mean is 22, and the later mean at initial shares is 20.5. The increase of 2 decomposes into 0.5 at fixed shares and 1.5 from changing shares evaluated at later pay. Relative to the initial mean, these are 2.5 and 7.5 percentage points of growth. Neither component identifies an individual causal effect.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/hourly-means.en.svg" alt="Weighted hourly income by sex and region in Brazil" width="720">
</p>

*Figure 1 — This cross-sectional comparison shows group means and their confidence intervals. The national mean of R$22.60 per hour summarizes the entire sample, including the groups shown.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/labor_market_and_wage_modeling/outputs/figures/hourly_means.json).

Continue with [Causal Inference and Econometrics](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics).

## Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

Explore the [Portfolio](https://eduardojr-pereira.github.io/data-science-portfolio/) and check how a project defines its population and evaluation metric.

## Study materials

- **Technical guide** · [06_analises_praticas_e_interpretacao.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/06_analises_praticas_e_interpretacao.pdf)
- **Practice notebook** · [06_analises_praticas_e_interpretacao.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/06_analises_praticas_e_interpretacao.ipynb)

## References

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- The Turing Way Community. *The Turing Way: A handbook for reproducible, ethical and collaborative research*. Version 1.2.3 (2025), archived release: [DOI](https://doi.org/10.5281/zenodo.15213042). [Online guide](https://book.the-turing-way.org/reproducible-research/reproducible-research/) (accessed 9 December 2026).

[↑ Back to top](#wiki-top)
