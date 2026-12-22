<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina">Português</a></p>

*Learning objectives, model families and generalization*

## Empirical risk and regularization

Supervised learning estimates a mapping from inputs to observed targets; unsupervised learning seeks structure without task-specific labels. Semi-supervised learning uses labeled and unlabeled observations under additional assumptions. Reinforcement learning studies sequential decisions with rewards and environment dynamics, not merely supervised classification. The learning objective must reflect the intended deployment population and task.

A common supervised objective minimizes a sample-average loss plus a complexity penalty Ω, weighted by λ≥0. The population risk is an expectation over future data; minimizing the empirical risk alone need not minimize that expectation. Regularization encodes a preference among functions and can reduce estimation variance at the cost of bias.

$$
\hat f\in\arg\min_{f\in\mathcal F}\left[\frac1n\sum_{i=1}^n\ell(y_i,f(x_i))+\lambda\Omega(f)\right]
$$

**Where:**

- $\hat f$: selected minimizing rule.
- $f$: candidate prediction rule.
- $\mathcal F$: candidate class.
- $n$: number of training examples.
- $i$: example index.
- $x_i$: input of example i.
- $y_i$: observed response.
- $f(x_i)$: predicted response.
- $\ell$: loss comparing observed and predicted responses.
- $\lambda$: penalty weight.
- $\Omega(f)$: penalty on the rule.

## Model families and trade-offs

Ensembles combine predictions from multiple models. Bagging and boosting differ in how the component models learn from the data.

Linear regression uses an additive linear predictor; logistic regression applies the inverse logit (logistic function) to a linear predictor $\eta=\beta_0+\boldsymbol{x}^{\mathsf{T}}\boldsymbol{\beta}$ to model binary probabilities: $p=1/(1+e^{-\eta})$. Equivalently, the logit link is $\mathrm{logit}(p)=\ln(p/(1-p))=\eta$.

**Where:** $\beta_0$ is the intercept. The transpose $\mathsf{T}$ turns the feature vector $\boldsymbol{x}$ into a row so its product with the coefficient vector $\boldsymbol{\beta}$ gives a weighted sum. $\eta$ is the log odds and $p$ is the event probability.

Trees recursively partition the feature space, allowing interactions and nonlinearities but potentially high variance. Bagging combines estimates fit to resampled data; random forests additionally randomize feature selection. Boosting builds an additive ensemble sequentially to improve a loss.

Kernel methods represent similarity in an induced feature space. Nearest-neighbor methods depend critically on scale, distance and dimensionality.

Clustering methods require a notion of structure. K-means minimizes within-cluster squared Euclidean distances and favors compact groups under its geometry; density-based methods use neighborhood density and can mark points as noise. A cluster is not automatically a real-world class. Assess stability, sensitivity to preprocessing and relevance to the scientific question, rather than treating an internal score as ground truth.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/silhouette-euclidean.en.svg" alt="K-means silhouette falls from 0.20 to 0.16 as k increases" width="720">
</p>

*Figure 1 — Two clusters score highest among the five Euclidean solutions tested. Even that score suggests limited separation.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/cardiovascular_patient_segmentation/outputs/figures/silhouette_euclidean.json).

## Worked example: logistic scores

Consider a hypothetical model with log-odds η=−2+0.5x. At x=4 the score is zero and the estimated probability is 0.5. Increasing x by one multiplies the modeled odds by exp(0.5)≈1.65, not the probability by 1.65. At x=5 the probability is approximately 0.622. The meaning depends on the units and model specification; calibration, representativeness and confounding are separate issues. A regression coefficient is not automatically a causal effect. At x=8 and x=9, the same one-unit increase changes the probability from approximately 0.881 to 0.924. The odds multiplier is unchanged, but the probability difference is smaller.

$$
p(x)=\frac{1}{1+e^{-(-2+0.5x)}}
$$

**Where:**

- $p(x)$: estimated event probability.
- $x$: predictor.
- $-2$: log-odds intercept.
- $0.5$: increase in log odds per unit increase in x.
- $e$: base of the natural logarithm.

## Diagnose the learning curve

Compare training and validation error at increasing training sizes using the same sampling design. Low training error and much higher validation error suggest testing stronger regularization or more representative observations. When both remain high, check label quality and feature representation before adding complexity. Neither pattern alone identifies the cause.

Continue with [Model Interpretability](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability).

## Related articles

- [Mathematical Foundations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations)
- [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning)

## Study materials

- **Technical guide** · [07_regressao_logistica.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/07_regressao_logistica.pdf)
- **Practice notebook** · [07_regressao_logistica.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/07_regressao_logistica.ipynb)

## References

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Back to top](#wiki-top)
