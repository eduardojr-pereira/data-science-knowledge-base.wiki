<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning">Português</a></p>

*When should a deployed model be replaced?*

## Version the decision

A retailer forecasts returns within 30 days of purchase. For each prediction, record the decision time, feature definitions, model release and decision threshold. Keep the training snapshot, evaluation split and transformation versions together. For reproducibility, reconstruct a past prediction using only information available at its original timestamp.

<a id="population-drift"></a>

## Distinguish a broken feed from a changing population

Suppose missing delivery times increase from 2% to 12% in two batches of 1,000 orders. That is 100 additional missing values. First compare feature calculations in training and serving on the same orders. If one application version stopped sending timestamps, fix the input and replay affected records before considering retraining.

A change in $P(X)$ can occur while $P(Y\mid X)$ stays stable. Conversely, a new return policy can alter the conditional relationship even if the observed inputs look familiar. Check feature quality immediately. Evaluate calibration and error costs only on cohorts with enough follow-up to observe returns.

<a id="shadow-deployment"></a>

## Rehearse a rollback

Run the candidate beside the current model on the same requests without changing decisions. Compare missing predictions, latency and disagreement by segment. Define who can stop the rollout, which release to restore and how to verify recovery. Rolling back weights alone can fail when the feature schema has changed.

A shadow run measures technical behavior. To estimate the effect of a new policy on returns, design a separate comparison of outcomes under the two policies.

## Related articles

[Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality) · [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) · [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)

## Study materials

- **Technical guide** · [15_pipeline_reproduzivel.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/15_pipeline_reproduzivel.pdf)
- **Practice notebook** · [15_pipeline_reproduzivel.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/15_pipeline_reproduzivel.ipynb)

## References

- Zinkevich, M. [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[↑ Back to top](#wiki-top)
