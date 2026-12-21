<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning">Português</a></p>

*When should a deployed model be replaced?*

## Version the decision

A retailer forecasts returns within 30 days of purchase. For each prediction, record the decision time, feature definitions, model release and decision threshold. Keep the training snapshot, evaluation split and transformation versions together. For reproducibility, reconstruct a past prediction using only information available at its original timestamp.

<a id="population-drift"></a>

## Distinguish a broken feed from a changing population

Across two batches of 1,000 orders each, the number missing a delivery time rises from 20 to 120, or from 2% to 12%. That is 100 additional missing values. What changed in data collection? First compare feature calculations in training and serving on the same orders. If one application version stopped sending timestamps, fix the input and replay affected records before considering retraining.

Here $X$ represents the order features and $Y$ indicates whether the order is returned within 30 days. Input drift, a change in $P(X)$, can occur while $P(Y\mid X)$ stays stable. Conversely, a new return policy can alter the conditional relationship even if the observed inputs look familiar. Check feature quality immediately. Evaluate calibration and error costs only on cohorts with enough follow-up to observe returns. For a target defined as return within 30 days, an order observed for only ten days without a return is not yet a confirmed negative. This immature outcome differs from a missing input timestamp.

<a id="shadow-deployment"></a>

## Test the candidate in parallel

In **shadow deployment**, the candidate scores the same requests as the live model. Only the live model drives decisions. Compare missing predictions, latency and disagreement by segment.

## Rehearse a rollback

Assign an operator to restore the previous model, transformations and input schema in a test environment. Replay a fixed set of requests. Verify that every expected prediction returns within the agreed latency limit and matches the archived score within a predefined tolerance. A shadow run alone cannot establish the effect of a new return policy.

## Related articles

[Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality) · [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) · [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)

## Study materials

- **Technical guide** · [15_pipeline_reproduzivel.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/15_pipeline_reproduzivel.pdf)
- **Practice notebook** · [15_pipeline_reproduzivel.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/15_pipeline_reproduzivel.ipynb)

## References

- Zinkevich, M. [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[↑ Back to top](#wiki-top)
