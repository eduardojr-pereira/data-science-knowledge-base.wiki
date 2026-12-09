<a id="wiki-top"></a>

<div align="center">

# Practical Applications

*Independent illustrative studies and methodological choices*

</div>

---

### Economics and finance

Consider a synthetic credit-screening study where a prediction estimates the probability of an adverse outcome within a defined horizon. The unit is an application at decision time; inputs must be available at that time. A temporally later evaluation better reflects prospective use than a random split if policies and economic conditions evolve. The outcome is influenced by the selection of approved applicants, so outcomes observed only among approvals may not identify risk in all applicants. Calibration, expected decision cost and subgroup performance matter; a predictive association between income and the outcome does not establish the effect of raising income. This is a methodological example, not evidence about a real lender.

For wage analysis, define whether the target is a descriptive population contrast, a predictive conditional wage or a causal effect of schooling. The same covariates do not justify all three targets. Survey weights, employment selection and omitted confounders can matter. Avoid interpreting an adjusted wage coefficient as causal without identification assumptions.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Health and social sciences

A hypothetical screening model predicts whether individuals require further assessment. Separate individuals rather than individual measurements across training and evaluation, and distinguish the development population from the target population. In a low-prevalence setting, a model may achieve high accuracy by predicting absence for everyone. Report sensitivity, specificity, predictive values, calibration and the consequences of follow-up; the model's use requires domain-specific independent validation.

In a hypothetical study of a public program, outcomes may differ because recipients were selected by need rather than by random allocation. A comparison of recipient and non-recipient means therefore need not identify the program effect. Specify eligibility, timing, comparison, possible confounding and interference. If identification assumptions cannot be defended, report a descriptive association with limitations rather than a causal claim.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Industry and scientific research

In predictive maintenance, an event may occur after several correlated sensor readings from the same machine. Random row-wise splits can expose the model to the same machine or failure episode on both sides. Define forecast horizon, censoring, operational lead time and cost of false alarms. Compare with a simple threshold or persistence baseline; evaluate by machine and time as required by the deployment question.

In image-based research, a segmentation method may have similar overlap scores for two samples but fail near a scientifically important boundary in one. Validate at the correct experimental unit, quantify annotation variability and inspect error structure. For all cases, archive the question, data definitions, evaluation design, results, limitations and an independent route to validation. Examples in this article are synthetic reasoning exercises and do not report empirical performance.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### References

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [Source](https://miguelhernan.org/whatifbook)
- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [Source](https://doi.org/10.1007/978-3-031-38747-0)
- The Turing Way Community. *The Turing Way: A handbook for reproducible, ethical and collaborative research*. Version 1.2.3 (2025), archived release: [DOI](https://doi.org/10.5281/zenodo.15213042). [Online guide](https://book.the-turing-way.org/reproducible-research/reproducible-research/) (accessed 9 December 2026).

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>
