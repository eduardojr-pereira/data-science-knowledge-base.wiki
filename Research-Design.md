<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa">Português</a></p>

*Questions, sampling, identification and causal effects*

## Questions and study populations

A scientific question specifies a phenomenon, population, outcome, comparison and time frame. Descriptive, predictive and causal questions differ in the claims that their designs can support. Formulate a hypothesis that could be contradicted by observations; document decisions made after examining outcomes separately from those made in advance. Exploration generates hypotheses; confirmation requires evidence not consumed by the same selection process.

Who can enter the sample? The sampling frame is the operational list or mechanism through which eligible population units can be sampled. Define inclusion criteria, unit of observation and unit of analysis. Probability sampling enables design-based inference when inclusion probabilities and the design are respected. Convenience sampling may introduce selection bias; increasing its size reduces some random variation but does not repair systematic undercoverage. Stratified, clustered and repeated-measurement designs require estimators and uncertainty methods appropriate to their dependence and weights. Random sampling supports population generalization; random treatment allocation supports causal comparability. They are not interchangeable.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/sample-flow.en.svg" alt="Labor survey records retained after each eligibility filter" width="720">
</p>

*Figure 1 — The largest reduction comes from restricting the sample to employed people. The resulting income estimate answers a question about that population.* [Source](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/labor_market_and_wage_modeling/outputs/figures/sample_flow.json).

## Causal identification

Confounding can arise when prior experience influences both enrollment and later earnings. Compare the groups before training begins.

Let Y(1) and Y(0) be the potential outcomes for a well-defined intervention and its comparator. The average treatment effect is their expected difference. For any one unit, only the outcome under the realized intervention is observed. Under consistency, exchangeability and positivity, an observational contrast adjusted for appropriate pre-treatment covariates may identify the effect. These assumptions are scientific and cannot be established by predictive accuracy alone. Interference between units requires an explicit extension of the treatment definition and assumptions.

$$
\mathrm{ATE}=\mathbb{E}[Y(1)-Y(0)]
$$

**Where:**

- $\mathrm{ATE}$: average treatment effect in the target population.
- $\mathbb{E}$: expectation operator.
- $Y(1)$: potential outcome under treatment.
- $Y(0)$: potential outcome without treatment.

A confounder is a common cause of treatment and outcome in a causal model. A collider is a common effect of two variables on a causal path; conditioning on it can open an otherwise blocked path and induce association. A mediator lies along a causal path from treatment to outcome; adjusting for it can change the target effect. A causal diagram helps make such assumptions explicit. Randomization removes systematic allocation differences in expectation, but does not guarantee identical realized groups, adherence, complete follow-up or external validity. Suppose students are randomly assigned to one of two course formats. Both the assigned format and prior motivation affect the probability of completing the course. Among students who finish, format and motivation may therefore be associated despite random assignment. Completion is the collider.

## Worked example: randomized comparison

In a hypothetical experiment, 100 units are assigned to each arm. There are 30 events in the intervention group and 20 in the comparator. The estimated risk difference is 0.10 (10 percentage points); the risk ratio is 1.5. With independent Bernoulli outcomes, the unpooled approximate standard error of the risk difference is √(0.30×0.70/100+0.20×0.80/100)≈0.061. An approximate 95% interval is −0.019 to 0.219. The estimate alone does not settle the direction of the effect with high confidence; missing outcomes, clustering or protocol deviations could change the analysis. The example is synthetic.

## Design an A/B test before inspecting outcomes

Randomize users, keeping their assignment across visits. Define conversion within seven days as the primary outcome and choose a minimum effect worth acting on. With a 10% baseline, a rise to 12% is two percentage points or 20% in relative terms. Use the baseline, target effect, significance level and desired power to plan sample size. Specify the stopping rule and allow both groups the full observation window. Analyze by assignment, including people who never opened the new screen.

Continue with [Causal Inference and Econometrics](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics).

## Related articles

- [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics)
- [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

## Study materials

- **Technical guide** · [04_amostragem_e_experimentos.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/04_amostragem_e_experimentos.pdf)
- **Practice notebook** · [04_amostragem_e_experimentos.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/04_amostragem_e_experimentos.ipynb)

## References

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [openintro.org](https://www.openintro.org/book/os/)

[↑ Back to top](#wiki-top)
