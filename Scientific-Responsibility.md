<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade">Português</a></p>

*Accountability, governance and reliable evidence*

## Fairness and accountability

Calibration trade-offs arise when the same score must carry the same meaning across groups and a decision rule must also equalize error rates. Check these requirements separately. If the same score means the same risk in both groups, will the error rates match?

Data and labels are products of measurement and institutional processes. Selection, historical decisions, incomplete coverage, proxy variables and labeling error can produce unequal consequences. Fairness is not a single universal scalar: demographic parity compares positive decision rates, equal opportunity compares true-positive rates, and equalized odds compares true- and false-positive rates across groups. Calibration concerns the relationship between predicted probabilities and observed event frequencies. These criteria can conflict, particularly under differing base rates and imperfect prediction. The chosen criterion must be justified in the decision context, with the affected populations and uncertainty explicitly considered.

A model is only one part of a decision system. Document intended and excluded uses, error costs, appeal mechanisms, human oversight and consequences of feedback. A statistically accurate prediction may support a harmful or unjustified intervention. Removing a sensitive column does not prevent other inputs from acting as proxies.

For example, in a synthetic audit, group A has 80 true positives among 100 actual positives and group B has 30 among 50. Their true-positive rates are 0.8 and 0.6, a gap of 0.2. This alone does not determine fairness: uncertainty, false-positive rates, selection of groups, label quality and downstream consequences must be examined. A documented disparity is evidence for investigation, not automatic proof of a specific cause. Both groups therefore have 20 false negatives, but their false-negative rates are 20% and 40%. Ask who bears the consequences of missed positives and how the decision rule affects them.

Now suppose A has 10 false positives among 200 actual negatives and B has 8 among 80. The false-positive rates are 5% and 10%. Which group faces more false alarms per 100 negatives? Explain why comparing counts alone reverses the conclusion.

## Privacy and governance

Data minimization, purpose limitation, access controls, retention policies and provenance address different aspects of responsible data handling. Pseudonymization replaces direct identifiers but does not by itself prevent re-identification through auxiliary information. Privacy guarantees require a defined adversary or mathematical model. Under ε-differential privacy, the probability of any output event S of a randomized mechanism M on neighboring datasets D and D' satisfies the inequality below; the definition of adjacency matters. A smaller ε imposes a stronger bound in this pure form, with possible utility costs. Composition of releases requires privacy accounting.

$$
P[M(D)\in S]\le e^\varepsilon P[M(D')\in S]
$$

**Where:**

- $D$: first dataset.
- $D'$: neighboring dataset.
- $M$: randomized mechanism.
- $S$: set of possible outputs.
- $P$: probability over the randomness of M.
- $\varepsilon$: privacy parameter.
- $e^\varepsilon$: multiplicative bound.

Ethical governance is broader than legal compliance. Applicable laws and licenses must be checked for the particular jurisdiction, use and date; no universal legal authorization follows from data availability.

## Reproducibility and independent evidence

A reproducible analysis records data identities and access restrictions, transformations, environment, code, randomization, evaluation design, results and limitations. A checksum establishes identity of bytes, not scientific validity. A fixed seed may aid rerunning but does not guarantee identical results across all numerical platforms. Distinguish repeat execution of an analysis from independent replication of a scientific finding using new evidence. When data cannot be shared, document why and provide an authorized validation route rather than claiming unrestricted reproducibility.

## Make a result independently checkable

For a restricted dataset, publish a schema, a synthetic example and a precise aggregation rule when permitted. Record the exclusion counts at each step and explain how an authorized reviewer could reproduce the estimate. A matching file hash establishes byte identity but cannot establish consent, representativeness or validity.

Continue with [Machine Learning Operations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations).

## Related articles

- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)
- [Practical Applications](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Practical-Applications)

## Study materials

- **Technical guide** · [17_interpretabilidade_reprodutibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/17_interpretabilidade_reprodutibilidade.pdf)
- **Practice notebook** · [17_interpretabilidade_reprodutibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/17_interpretabilidade_reprodutibilidade.ipynb) — use it to check whether an interpretation can be reproduced.

## References

- Barocas, S.; Hardt, M.; Narayanan, A. (2023). *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press. [fairmlbook.org](https://fairmlbook.org/)
- Dwork, C.; Roth, A. (2014). *The Algorithmic Foundations of Differential Privacy*. [DOI](https://doi.org/10.1561/0400000042)
- The Turing Way Community. *The Turing Way: A handbook for reproducible, ethical and collaborative research*. Version 1.2.3 (2025), archived release: [DOI](https://doi.org/10.5281/zenodo.15213042). [Online guide](https://book.the-turing-way.org/reproducible-research/reproducible-research/) (accessed 9 December 2026).

[↑ Back to top](#wiki-top)
