<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sele%C3%A7%C3%A3o-de-M%C3%A9todos-e-Interpreta%C3%A7%C3%A3o">Português</a></p>

*Objectives, assumptions and scientific decisions*

## From the question to the model

A method is justified by its target, data structure, assumptions and cost of error. A descriptive question may need only a distribution or a group contrast. A predictive question requires a forecast or a decision rule evaluated on representative unseen observations. A causal question requires an identification strategy before estimation. The same regression equation can serve all three, but its interpretation and validity conditions differ.

| Problem | Candidate approach | Critical check |
|---|---|---|
| Continuous prediction | Linear or nonlinear regression | Scale, residuals, generalization |
| Binary outcome | Logistic model or classifier | Calibration, class prevalence, decision costs |
| Time-dependent outcome | Temporal or state-space model | Forecast origin, seasonality, temporal leakage |
| Unlabeled structure | Clustering or dimensionality reduction | Representation, distance, stability |
| Intervention effect | Randomized or justified observational design | Identification assumptions |

Start with a simple baseline and increase complexity only when it addresses a diagnosed limitation. Model capacity, interpretability and latency are competing objectives; no method dominates under every data-generating process.

## Interpretation and diagnostic reasoning

For model interpretation, specify the quantity first. A change of one unit on a log-odds scale has a different meaning on the probability scale.

A coefficient describes a model-dependent relationship under its parameterization. In a linear additive regression, a slope describes a fitted difference holding other predictors fixed; this may not describe an experimentally feasible intervention. Correlated predictors can destabilize coefficient estimates. Residual plots can reveal heteroscedasticity, nonlinear patterns or dependence; failure to find a pattern is not proof that assumptions hold.

Global interpretation summarizes model behavior over a population; local interpretation explains a particular prediction relative to a specified reference. Permutation importance measures a performance change under a perturbation of an input, not intrinsic or causal importance. Correlated features can share or distort such importance. Partial dependence may average predictions in regions with little data support. Explain the reference distribution and assess stability across valid samples.

For a fitted regression, the raw residual is the observed response minus its fitted value, eᵢ=yᵢ−ŷᵢ. A residual is not the unobserved population error, and other residual definitions are useful for non-Gaussian models. Training residuals do not by themselves estimate error on new observations.

## Worked example: decision costs

Decision loss assigns a cost to each action and outcome. Weight those costs by the corresponding probabilities to compare actions.

Suppose a false positive costs 2 units, a false negative costs 8 units, and correct decisions have zero cost. Let p=P(Y=1|X=x) be the true conditional event probability given all decision information X=x. With constant costs, acting has conditional expected loss 2(1−p), while not acting has loss 8p. Acting is Bayes-optimal when p>0.2, if there are no further constraints. At p=0.2, both actions have expected loss 1.6 units.

If p is instead a score calibrated so that P(Y=1|p)=p, the threshold minimizes expected loss among rules using only that score; aggregate calibration does not guarantee optimality among rules using all X. Estimated probabilities, heterogeneous costs and capacity constraints may change the optimal policy. Evaluate the decision policy independently.

$$
2(1-p)<8p\iff p>0.2
$$

## Choose the unit of evaluation

For demand by store, choose the split before the algorithm. To forecast next month for existing stores, reserve later months. To predict for a new store, hold out entire stores. To open stores next year, combine both restrictions. A model can pass the first test by memorizing store effects and fail the other two.

Continue with [Model Interpretability](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability).

## Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)

## Study materials

- **Technical guide** · [01_fundamentos_ml.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/01_fundamentos_ml.pdf)
- **Practice notebook** · [01_fundamentos_ml.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/01_fundamentos_ml.ipynb)

## References

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [otexts.com](https://otexts.com/fpp3/)

[↑ Back to top](#wiki-top)
