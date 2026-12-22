<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica">Português</a></p>

*Uncertainty, estimation and evidence*

## Probability models

Probability describes uncertainty under a specified model. Conditional probability changes the reference population to events satisfying the conditioning event. Independence means that the joint distribution factorizes; zero covariance is weaker except under special distributional assumptions. A random variable maps outcomes to numerical values; its expectation is a distribution-weighted mean and its variance measures dispersion around that expectation. A distribution is a model of variability, not a guarantee that the observed sample is representative.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/probability-distributions.en.svg" alt="Two discrete distributions and a normal density" width="720">
</p>

*Figure 1 — Each bar gives a probability. For the normal curve, probability is the area over an interval.* [Source](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/06_distribuicoes_de_probabilidade.ipynb).

For events A and B with P(A)>0 and P(B)>0, conditional probability is defined by P(A|B)=P(A∩B)/P(B). The reverse conditional is P(B|A)=P(A∩B)/P(A). Equating these two factorizations of the joint probability gives Bayes' rule below. It relates a prior P(A), the probability of evidence under A, and the marginal probability of the evidence. If P(A)=0 and P(B)>0, then P(A|B)=0 directly; the elementary reverse conditional P(B|A) is undefined.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

**Where:**

- $A$: event of interest.
- $B$: evidence.
- $P(A)$: prior probability.
- $P(A\mid B)$: updated probability.
- $P(B\mid A)$: probability of the evidence given A.
- $P(B)$: overall probability of the evidence.

## Estimation and uncertainty

An estimand is the target quantity; an estimator is a rule applied to sample data; an estimate is its realized value. Bias is the difference between the estimator's expectation and the target; variance describes its repeated-sampling dispersion. Under independent identically distributed observations with finite variance σ², the sample mean has variance σ²/n. Dependence or unequal sampling probabilities can invalidate that simple expression. The central limit theorem supports normal approximations under appropriate conditions, not the claim that the observations themselves are normally distributed.

$$
\mathrm{Var}(\bar X)=\frac{\sigma^2}{n}
$$

**Where:**

- $\bar X$: sample mean.
- $n$: number of observations.
- $\sigma^2$: variance of one observation.
- $\mathrm{Var}(\bar X)$: variance of the mean across samples of equal size.

A confidence interval is produced by a procedure with a specified repeated-sampling coverage under its assumptions. A 95% frequentist interval is not a 95% posterior probability statement about a fixed parameter. A Bayesian credible interval has a posterior interpretation conditional on a model, prior and data. A p-value is a probability, under the null model, of a test statistic at least as extreme as observed; it is not the probability that the null is true. Effect sizes, uncertainty, multiplicity and practical relevance must accompany testing.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/bootstrap-mean.en.svg" alt="Histogram of 2,000 resampled means" width="720">
</p>

*Figure 2 — The dashed lines mark the 2.5th and 97.5th percentiles of bootstrap means from 35 synthetic observations.* [Source](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/07_inferencia_e_intervalos_de_confianca.ipynb).

## Worked example: base rates

In a hypothetical population of 10,000 people, 100 have a condition. A test has 90% sensitivity and 95% specificity. In expectation there are 90 true positives and 495 false positives. Among the 585 expected positive results, 90 are true positives. The positive predictive value is only 90/585≈15.38%. This is a mathematical illustration, not evidence about any clinical test. The result changes with prevalence and test performance; population transport and sampling must be justified. If prevalence rises to 5% with the same sensitivity and specificity, the expected counts are 450 true positives and 475 false positives. Positive predictive value becomes 450/925 ≈ 48.65%. Only prevalence changed in this hypothetical comparison.

## Update an uncertain rate

For independent trials with the same success probability, a uniform Beta(1, 1) prior and three successes in ten trials yield a Beta(4, 8) posterior. Its mean is 4/12, compared with the observed proportion of 3/10. Repeat with a Beta(2, 2) prior. The mean becomes 5/14. Reporting this sensitivity helps readers distinguish evidence supplied by observations from assumptions supplied by the prior.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/beta-update.en.svg" alt="Beta density before and after observing 18 successes in 30 trials" width="720">
</p>

*Figure 3 — In a second synthetic example, 18 successes and 12 failures update Beta(2, 2) to Beta(20, 14). The posterior concentrates near 0.6.* [Source](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/09_inferencia_bayesiana.ipynb).

Continue with [Causal Inference and Econometrics](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics).

## Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization)

## Study materials

- **Technical guide** · [07_inferencia_e_intervalos_de_confianca.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/07_inferencia_e_intervalos_de_confianca.pdf)
- **Practice notebook** · [07_inferencia_e_intervalos_de_confianca.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/07_inferencia_e_intervalos_de_confianca.ipynb)

## References

- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [openintro.org](https://www.openintro.org/book/os/)

[↑ Back to top](#wiki-top)
