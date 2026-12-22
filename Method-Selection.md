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

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/knn-validation.en.svg" alt="Training and validation macro F1 by neighbor count on Iris" width="720">
</p>

*Figure 1 — With one neighbor, training F1 reaches 1 while validation F1 is lower. Whiskers show the standard deviation across validation folds.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/knn_validation.json).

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

**Where:**

- $p$: event probability.
- $2(1-p)$: expected cost of acting.
- $8p$: expected cost of doing nothing.
- $0.2$: probability threshold at which costs are equal.

Now suppose only one intervention is available and three cases have probabilities 0.25, 0.40 and 0.70. With the same costs and equal resource requirements, the expected saving from acting rather than not acting is 10p − 2: respectively 0.5, 2 and 5 units. All three actions have positive expected savings, but the third maximizes the saving under the capacity constraint. Unequal costs or resource requirements can change this ordering.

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
