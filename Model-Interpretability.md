<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Interpretabilidade-de-Modelos">Português</a></p>

*Which question does an explanation answer?*

## Separate three questions

A model estimates delivery delays from distance, route and departure time. An analyst may ask which features support performance across the network, why a particular trip received a high score or whether rescheduling it would help. The first question concerns global behavior, the second concerns a local explanation of one prediction and the third requires evidence about an intervention.

<a id="permutation-importance"></a>

<a id="measure-reliance-on-a-feature"></a>

## Permutation importance and global model reliance

For a fixed model and a score where larger is better, compute the score on held-out data. Shuffle one column across observations, predict again and measure the drop. Repeat the shuffle $R$ times. For a loss, reverse the subtraction.

$$
I_j=s_0-\frac{1}{R}\sum_{r=1}^{R}s_{j,r}
$$

**Where:**

- $I_j$: importance of feature j, in the same units as the score.
- $j$: feature index.
- $s_0$: original score.
- $s_{j,r}$: score after shuffling feature j in repetition r.
- $r$: repetition index.
- $R$: number of repetitions.

With a baseline score of 0.82 and shuffled scores of 0.76, 0.78 and 0.77, importance is 0.05 score units. The spread across shuffles measures randomness in this procedure conditional on the sample and fitted model. It omits uncertainty from sampling and training.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/permutation-importance.en.svg" alt="Ten features ranked by the decrease in average precision" width="720">
</p>

*Figure 1 — Permuting texture_worst yields the largest mean drop in average precision. Bars show the mean and whiskers show one standard deviation across outer folds.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/permutation_importance.json).

## Test the explanation

Route may reveal most of the distance. A small drop after permuting distance could reflect redundancy. Conversely, shuffling can create impossible trips. Compare grouped permutations and inspect realistic cases within routes. Report the metric and the population alongside the ranking. For a joint permutation, apply the same row permutation to distance and route, preserving their internal pairing. Compare the score drop with individual permutations; relationships with other features may still be broken.

For a local additive explanation, identify the reference prediction and scale. Contributions expressed in log-odds cannot be added directly to a probability. Change the reference group and check which conclusions survive.

## Related articles

[Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning) · [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) · [Causal Inference and Econometrics](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics)

## Study materials

- **Technical guide** · [17_interpretabilidade_reprodutibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/17_interpretabilidade_reprodutibilidade.pdf)
- **Practice notebook** · [17_interpretabilidade_reprodutibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/17_interpretabilidade_reprodutibilidade.ipynb)

## References

- scikit-learn. [Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html)

[↑ Back to top](#wiki-top)
