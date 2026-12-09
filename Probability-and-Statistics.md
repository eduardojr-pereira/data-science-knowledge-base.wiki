<a id="wiki-top"></a>

<div align="center">

# Probability and Statistical Inference

*Uncertainty, estimation and evidence*

</div>

---

### Probability models

Probability describes uncertainty under a specified model. Conditional probability changes the reference population to events satisfying the conditioning event. Independence means that the joint distribution factorizes; zero covariance is weaker except under special distributional assumptions. A random variable maps outcomes to numerical values; its expectation is a distribution-weighted mean and its variance measures dispersion around that expectation. A distribution is a model of variability, not a guarantee that the observed sample is representative.

For events A and B with P(A)>0 and P(B)>0, conditional probability is defined by P(A|B)=P(A∩B)/P(B). The reverse conditional is P(B|A)=P(A∩B)/P(A). Equating these two factorizations of the joint probability gives Bayes' rule below. It relates a prior P(A), the probability of evidence under A, and the marginal probability of the evidence. If P(A)=0 and P(B)>0, then P(A|B)=0 directly; the elementary reverse conditional P(B|A) is undefined.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Estimation and uncertainty

An estimand is the target quantity; an estimator is a rule applied to sample data; an estimate is its realized value. Bias is the difference between the estimator's expectation and the target; variance describes its repeated-sampling dispersion. Under independent identically distributed observations with finite variance σ², the sample mean has variance σ²/n. Dependence or unequal sampling probabilities can invalidate that simple expression. The central limit theorem supports normal approximations under appropriate conditions, not the claim that the observations themselves are normally distributed.

$$
\operatorname{Var}(\bar X)=\frac{\sigma^2}{n}
$$

A confidence interval is produced by a procedure with a specified repeated-sampling coverage under its assumptions. A 95% frequentist interval is not a 95% posterior probability statement about a fixed parameter. A Bayesian credible interval has a posterior interpretation conditional on a model, prior and data. A p-value is a probability, under the null model, of a test statistic at least as extreme as observed; it is not the probability that the null is true. Effect sizes, uncertainty, multiplicity and practical relevance must accompany testing.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Worked example: base rates

In a hypothetical population of 10,000 people, 100 have a condition. A test has 90% sensitivity and 95% specificity. In expectation there are 90 true positives and 495 false positives. The positive predictive value is only 90/585≈15.38%. This is a mathematical illustration, not evidence about any clinical test. The result changes with prevalence and test performance; population transport and sampling must be justified.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### References

- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [Source](https://www.openintro.org/book/os/)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>
