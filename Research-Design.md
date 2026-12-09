<a id="wiki-top"></a>

<div align="center">

# Scientific Method and Research Design

*Questions, sampling, identification and causal effects*

</div>

---

### Questions and study populations

A scientific question specifies a phenomenon, population, outcome, comparison and time frame. Descriptive, predictive and causal questions differ in the claims that their designs can support. Formulate a hypothesis that could be contradicted by observations; document decisions made after examining outcomes separately from those made in advance. Exploration generates hypotheses; confirmation requires evidence not consumed by the same selection process.

Define the sampling frame (the operational list or mechanism through which eligible population units can be sampled), inclusion criteria, unit of observation and unit of analysis. Probability sampling enables design-based inference when inclusion probabilities and the design are respected. Convenience sampling may introduce selection bias; increasing its size reduces some random variation but does not repair systematic undercoverage. Stratified, clustered and repeated-measurement designs require estimators and uncertainty methods appropriate to their dependence and weights. Random sampling supports population generalization; random treatment allocation supports causal comparability. They are not interchangeable.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Causal identification

Let Y(1) and Y(0) be the potential outcomes for a well-defined intervention and its comparator. The average treatment effect is their expected difference. For any one unit, only the outcome under the realized intervention is observed. Under consistency, exchangeability and positivity, an observational contrast adjusted for appropriate pre-treatment covariates may identify the effect. These assumptions are scientific and cannot be established by predictive accuracy alone. Interference between units requires an explicit extension of the treatment definition and assumptions.

$$
ATE=E[Y(1)-Y(0)]
$$

A confounder is a common cause of treatment and outcome in a causal model. A collider is a common effect of two variables on a causal path; conditioning on it can open an otherwise blocked path and induce association. A mediator lies along a causal path from treatment to outcome; adjusting for it can change the target effect. A causal diagram helps make such assumptions explicit. Randomization removes systematic allocation differences in expectation, but does not guarantee identical realized groups, adherence, complete follow-up or external validity.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Worked example: randomized comparison

In a hypothetical experiment, 100 units are assigned to each arm. There are 30 events in the intervention group and 20 in the comparator. The estimated risk difference is 0.10 (10 percentage points); the risk ratio is 1.5. With independent Bernoulli outcomes, the unpooled approximate standard error of the risk difference is √(0.30×0.70/100+0.20×0.80/100)≈0.061. An approximate 95% interval is −0.019 to 0.219. The estimate alone does not settle the direction of the effect with high confidence; missing outcomes, clustering or protocol deviations could change the analysis. The example is synthetic.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Related articles

- [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics)
- [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### References

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [Source](https://miguelhernan.org/whatifbook)
- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [Source](https://www.openintro.org/book/os/)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>
