<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos">Português</a></p>

*Generalization, selection and scientific evaluation*

[Purpose and target population](#part-1) · [Partitioning and leakage](#part-2) · [Cross-validation and selection](#part-3) · [Metrics and decision thresholds](#part-4) · [Worked example: an imbalanced screening task](#part-5) · [Uncertainty, distribution shift and reporting](#part-6) · [Read a calibration table](#part-7) · [References](#part-8)

<a id="part-1"></a>

## Purpose and target population

A predictive model is useful only insofar as its performance transfers to the situations for which it was designed. Validation is the process of estimating that transfer using evidence not consumed by the fitting or selection process. Evaluation is broader: it defines the target population, losses, decision thresholds, uncertainty and practical consequences of using the model.

The predictive risk is the average loss we expect on a new observation from the target population.

$$
R_P(f)=\mathbb{E}_{(X,Y)\sim P}[L(Y,f(X))].
$$

**Where:**

- $R_P(f)$: expected loss under target distribution P.
- $P$: target joint distribution.
- $X$: predictors.
- $Y$: outcome.
- $f$: prediction rule.
- $f(X)$: prediction.
- $L$: loss function.
- $\mathbb E$: expectation operator.

An independent, representative test sample of size $n$ estimates this risk by $\widehat R(f)=n^{-1}\sum_{i=1}^n L(y_i,f(x_i))$. The estimate is conditional on the fitted rule and on the sampling design; a test set from the wrong population cannot establish generalization to the intended population.

<a id="part-2"></a>

## Partitioning and leakage

The unit of independence is dictated by the scientific problem, not by the number of rows. Repeated patient measurements, households, transactions from the same account and overlapping time windows can be dependent. If the intended deployment predicts future observations, training must precede evaluation in time. If it predicts new patients, measurements of a patient must not appear on both sides of the split.

| Design | Appropriate when | Main limitation |
|---|---|---|
| Random holdout | Exchangeable independent observations | May be unstable in small samples |
| Stratified split | Class balance matters and observations are exchangeable | Does not solve group dependence |
| Grouped split | New groups are the deployment unit | Few groups can limit precision |
| Chronological split | Future outcomes are the deployment target | Drift can make old periods unrepresentative |
| Nested cross-validation | Tuning and performance estimation must be separated | Computationally demanding; outer scores are not independent |

Data leakage occurs when information unavailable at prediction time or reserved for evaluation influences model fitting or selection. Fitting imputation, normalization, feature selection, oversampling or target encoding before partitioning can cause leakage. Each learned transformation must be fitted within the corresponding training partition, then applied to the validation partition without refitting. Deterministic operations may precede splitting only if their inputs cannot convey forbidden information.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/leakage-diagnostic.en.svg" alt="Wine classification accuracy for seen and unseen profiles" width="720">
</p>

*Figure 1 — In random folds, accuracy reaches 98% for previously seen profiles and 58% for unseen ones. The overall score hides this gap.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/wine_data_analysis/outputs/figures/leakage_diagnostic.json).

<a id="part-3"></a>

## Cross-validation and selection

In nested validation, an inner loop selects the configuration and an outer loop evaluates the entire selection procedure on unseen observations.

In $K$-fold cross-validation, partition the data into disjoint folds $I_1,\ldots,I_K$. Train a rule $f^{(-k)}$ without fold $k$ and evaluate it on that fold. A sample-weighted estimate is

$$
\widehat R_{CV}=\frac{1}{n}\sum_{k=1}^{K}\sum_{i\in I_k}L(y_i,f^{(-k)}(x_i)).
$$

**Where:**

- $\widehat R_{CV}$: cross-validation risk estimate.
- $n$: number of observations.
- $K$: number of folds.
- $k$: fold index.
- $I_k$: observation indices in fold k.
- $i$: observation index.
- $x_i$: predictors.
- $y_i$: observed outcome.
- $f^{(-k)}$: model trained without fold k.
- $L$: loss function.

In each round, the model trains on observations outside the held-out fold. The expression concerns the training procedure at the fold-specific training size, not necessarily the exact model refitted on all observations. Fold scores share training observations; treating them as independent replicates understates or otherwise mischaracterizes uncertainty.

Selecting the lowest validation error among many configurations can overfit the selection criterion itself (Cawley and Talbot, 2010). Nested cross-validation addresses this by choosing all hyperparameters inside each outer training partition using inner validation. The outer test fold is used only for evaluating the resulting pipeline. For a final production fit, retrain using a separately defined selection procedure on available development data. An untouched final holdout can provide an additional independent estimate; once used for tuning, it is no longer an untouched holdout.

Resampling constructs repeated samples or partitions of observed data to study a procedure. Cross-validation uses held-out subsets to estimate predictive performance, whereas the ordinary nonparametric bootstrap samples observations with replacement to approximate sampling variability under appropriate assumptions. Neither substitutes for an external sample from a different target population.

<a id="part-4"></a>

## Metrics and decision thresholds

Choose evaluation metrics by asking which errors matter and which cases belong in each denominator.

For regression, absolute error is in target units; squared error places greater weight on large deviations. For classification, the confusion matrix is threshold-dependent. Two ratios summarize different aspects of performance at a given threshold.

$$
\mathrm{Precision}=\frac{TP}{TP+FP},\qquad \mathrm{Recall}=\frac{TP}{TP+FN}.
$$

**Where:**

- $TP$: true positives.
- $FP$: false positives.
- $FN$: false negatives.
- $TP+FP$: all predicted positives.
- $TP+FN$: all actual positives.
- $TN$: true negatives, excluded from both ratios.

Denominators equal to zero require an explicit reporting convention. Accuracy may be misleading when classes are imbalanced. Ranking metrics assess ordering; calibration assesses whether predicted probabilities correspond to observed frequencies. Neither property implies the other. For probability predictions $p_i$ and observed binary outcomes $y_i$ (0 or 1), the Brier score is $n^{-1}\sum_i(p_i-y_i)^2$; smaller is better, but it reflects both calibration and discrimination-related properties.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/roc-curves.en.svg" alt="True positive rate against false positive rate across thresholds" width="720">
</p>

*Figure 2 — In the breast tumor classification project, curves near the upper left indicate strong discrimination. The inner selection procedure chose SVM in all five outer folds, so their curves coincide.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/roc_curves.json).

<a id="part-5"></a>

## Worked example: an imbalanced screening task

Consider a synthetic evaluation sample of 100 people, of whom 10 have the target condition. A model identifies eight true positives, produces 12 false positives, misses two positives and correctly identifies 78 negatives.

| Quantity | Calculation | Result |
|---|---|---:|
| Accuracy | $(8+78)/100$ | 86% |
| Precision | $8/(8+12)$ | 40% |
| Recall | $8/(8+2)$ | 80% |
| Specificity | $78/(78+12)$ | 86.67% |

An always-negative rule reaches 90% accuracy but zero recall. Thus the lower-accuracy model may be preferable when missing a positive has substantial consequences. This example does not establish clinical usefulness: the intended population, calibration, downstream confirmation, capacity constraints and harms must be assessed separately. The figures are illustrative, not results of a medical study.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/precision-recall-curves.en.svg" alt="Precision versus recall across thresholds in the tumor project" width="720">
</p>

*Figure 3 — Returning to the tumor data, precision drops near full recall. The selected procedure follows the SVM curve. These data differ from the 100 synthetic cases above.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/precision_recall_curves.json).

<a id="part-6"></a>

## Uncertainty, distribution shift and reporting

An evaluation report should state the unit of analysis, target population, partition logic, baseline, metric definitions, uncertainty method and any decisions informed by validation. Confidence intervals require assumptions compatible with the sampling process; bootstrap resampling of individual rows is inappropriate when dependence must be preserved at a group level. Performance may change when predictor distributions, outcome prevalence, or the relationship between predictors and outcomes changes. Monitoring and reassessment are distinct from proving that a model is generally valid.

Validation does not demonstrate a causal effect of model use. Establishing that an intervention improves outcomes can require a separate research design. For ranked recommendations, see [Recommender Systems](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Recommender-Systems).

<a id="part-7"></a>

## Read a calibration table

Group 100 held-out predictions near 0.30. If their mean is 0.30 and 18 events occur, the observed rate falls 12 percentage points below the mean prediction. Include the group size, examine uncertainty and repeat across score ranges. A ranking can stay identical after recalibration while the number of cases crossing a fixed threshold changes.

| Group | Predictions | Mean probability | Events | Observed frequency | Gap (observed − predicted) |
|---|---:|---:|---:|---:|---:|
| Low | 100 | 10% | 12 | 12% | +2 pp |
| Intermediate | 100 | 30% | 18 | 18% | −12 pp |
| High | 100 | 70% | 80 | 80% | +10 pp |

In this illustrative extension, 110 events occur among 300 cases, exactly the expected total. The gaps cancel in aggregate. Which group would receive the largest overestimate if you used its mean prediction to plan capacity?

For the intermediate group, a 95% Wilson interval for 18 events in 100 is approximately 11.7% to 26.7%, under an independent binomial sampling approximation with a common event probability. The mean prediction of 30% lies above that interval. Investigate the discrepancy rather than treating the interval as a complete calibration test: it does not account for model fitting, bin selection, heterogeneous probabilities or dependent observations.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/calibration-curves.en.svg" alt="Observed proportions against mean predictions for the tumor data" width="720">
</p>

*Figure 4 — In this separate example, points below the diagonal indicate overprediction. The SVM and selected procedure coincide. The Dummy baseline appears as one point.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/calibration_curves.json).

Continue with [Machine Learning Operations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations).

## Study materials

- **Technical guide** · [10_avaliacao_classificadores.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/10_avaliacao_classificadores.pdf)
- **Practice notebook** · [10_avaliacao_classificadores.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/10_avaliacao_classificadores.ipynb)

<a id="part-8"></a>

## References

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Cawley and Talbot (2010). On over-fitting in model selection and subsequent selection bias in performance evaluation. [JMLR](https://jmlr.csail.mit.edu/papers/v11/cawley10a.html).

[↑ Back to top](#wiki-top)
