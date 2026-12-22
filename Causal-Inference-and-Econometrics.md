<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Infer%C3%AAncia-Causal-e-Econometria">Português</a></p>

*What would have happened without the program?*

## Define the comparison

Suppose a city subsidizes professional training. The outcome is monthly earnings six months later, including zero earnings for people without work. Restricting the sample to people employed after training changes the population and can introduce selection bias if training affects employment.

Let $D$ indicate participation. The average effect on participants compares their earnings with training to the earnings those same people would have received without it.

$$
\mathrm{ATT}=E[Y(1)-Y(0)\mid D=1]
$$

**Where:**

- $Y(1)$ and $Y(0)$ are potential earnings with and without training.
- $D=1$ selects participants.
- The conditional expectation $E$ averages the difference over participants, giving the average treatment effect on the treated (ATT).

Only one outcome is observed per person. Motivation may affect both enrollment and earnings. Omitting it can make participation correlated with the regression error, a source of endogeneity. Draw those two arrows before choosing controls. Adjusting for job placement after training could remove part of the effect of interest.

## A comparison over time

Difference-in-differences relies here on parallel trends. Without training, the two groups would have experienced the same mean change in earnings. Their initial levels may differ.

In a synthetic panel, the same participants move from 1,800 to 2,100 monetary units on average. A comparison group moves from 2,000 to 2,150. Earnings rose by 150 in the comparison group. Under parallel untreated trends, adding that change to the participants’ initial 1,800 gives a counterfactual mean of 1,950.

| Group | Before | After |
|---|---:|---:|
| Participants | 1,800 | 2,100 |
| Comparison | 2,000 | 2,150 |

$$
\widehat{\mathrm{DiD}}=(2100-1800)-(2150-2000)=150
$$

**Where:**

- $\widehat{\mathrm{DiD}}$ is the difference-in-differences estimate.
- The first pair of parentheses gives the change in monthly earnings for participants (+300) and the second gives the change for the comparison group (+150).

The estimate is 150 per month. A factory opening only in the treated city during the same period could explain the entire contrast. Inspect earlier trends, anticipation, spillovers and attrition. Similar earlier trends cannot establish the missing future trajectory.

Suppose the participants would have experienced an additional increase of 50 even without the course, owing to a local shock affecting their group. The counterfactual mean becomes 2,000 and the adjusted contrast is 100. With an additional increase of 150, it becomes zero. These are sensitivity scenarios, not estimates of the shock from the observed table. Under parallel untreated trends and the other identification assumptions, the original contrast targets the average treatment effect among participants.

## When the design changes

Instrumental variables use an external source of variation in participation to identify a causal effect under additional assumptions.

Individual fixed effects absorb stable differences. Time effects absorb common shocks. Neither solves the factory problem. If course invitations were randomized, first estimate the effect of an invitation. Using it as an instrument for attendance additionally requires relevance, exclusion and, for a local effect among compliers, monotonicity. A job referral included with the invitation threatens exclusion.

## Related articles

[Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design) · [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics) · [Model Interpretability](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability)

## Study materials

- **Technical guide** · [04_amostragem_e_experimentos.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/04_amostragem_e_experimentos.pdf)
- **Practice notebook** · [04_amostragem_e_experimentos.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/04_amostragem_e_experimentos.ipynb) (research design prerequisite; does not reproduce the difference-in-differences example)

## References

- Cunningham, S. *Causal Inference: The Remix*. [Difference-in-Differences](https://mixtape.scunning.com/09-difference_in_differences) · [Instrumental Variables](https://mixtape.scunning.com/07-instrumental_variables)

[↑ Back to top](#wiki-top)
