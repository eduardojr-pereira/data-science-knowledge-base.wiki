<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Trilhas-de-Aprendizagem">Português</a></p>

*Competencies and prerequisite relationships*

[Six study paths](#part-1) · [Foundational competencies](#part-2) · [Analytical competencies](#part-3) · [Check your prerequisites](#part-4) · [Related articles](#part-5) · [References](#part-6)

<a id="part-1"></a>

## Six study paths

| Path | Suggested order | Evidence of learning |
|---|---|---|
| Data Analysis | [Computational Foundations and Programming](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computational-Foundations) → [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization) → [Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases) → [Practical Applications](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Practical-Applications) | Compare counts and rates in two groups and justify the denominator. |
| Data Science | [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics) → [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design) → [Method Selection and Interpretation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection) → [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) | Specify the target, sampling unit and validation split for a study. |
| Machine Learning | [Mathematical Foundations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations) → [Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning) → [Model Interpretability](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability) → [Machine Learning Operations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations) → [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) | Compare a baseline and a candidate and define a rollback criterion. |
| Data Engineering | [Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases) → [Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality) → [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing) | Replay one batch twice and reconcile totals by key. |
| Artificial Intelligence | [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning) → [Natural Language Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing) → [Computer Vision](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computer-Vision) → [Generative AI and Large Language Models](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Generative-AI-and-Large-Language-Models) | Build an error analysis separating representation, retrieval and generation. |
| Economics and Econometrics | [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics) → [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design) → [Causal Inference and Econometrics](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics) → [Time Series and Forecasting](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Time-Series-and-Forecasting) | Distinguish a wage forecast from an estimate of a training effect. |

<a id="part-2"></a>

## Foundational competencies

Begin with mathematical representation, probability and computational reasoning. A learner should be able to distinguish an observation from a variable, express a linear transformation, reason about conditional probabilities, explain a sample statistic and design a testable algorithm. These topics reinforce one another: vector operations express datasets, probability describes uncertainty, and programming implements the calculations. Work with small examples that can be verified manually before using automated methods.

Progress is demonstrated by explaining assumptions and deriving a result, not by completing a fixed number of tutorials. A useful self-assessment is to compute a conditional probability from a contingency table, implement a mean with explicit missing-value handling and explain how a change of units affects a distance-based procedure.

<a id="part-3"></a>

## Analytical competencies

Combine measurement, exploratory analysis, data modeling and scientific design. Explain the unit of analysis, detect a join that duplicates observations, compare rates with consistent denominators and distinguish prediction from causal identification. Then formulate a simple model, choose a loss and evaluation protocol, inspect residuals and quantify uncertainty. A valid negative result is preferable to an impressive score obtained from a contaminated evaluation.

A learner who already knows calculus may study probability and database design concurrently. Causal analysis benefits from statistical inference and research design; predictive modeling benefits from mathematical optimization, data preparation and independent validation.

```mermaid
flowchart TD
    M["Mathematics"]
    S["Probability and statistics"]
    P["Programming"]
    D["Data analysis and databases"]
    R["Research design"]
    C["Causal analysis"]
    F["Predictive modeling"]
    V["Independent validation"]
    T["Specialized domains"]
    M --> F
    S --> R
    S --> F
    P --> D
    D --> F
    D --> R
    R --> C
    F --> V
    V --> T
    C --> T
```

Arrows indicate useful conceptual prerequisites, not mandatory course order. The table above lists parallel study paths. In the diagram, mathematics and statistics support predictive modeling; statistics and data analysis support research design; programming supports data analysis and databases; data analysis also supports predictive modeling. Research design supports causal analysis; predictive modeling supports independent validation; validation and causal analysis support specialized domains.

<a id="part-4"></a>

## Check your prerequisites

Before studying text, vision or recommendation, check that you can separate training from evaluation. For text, explain how tokens become vectors. For images, trace a gradient and choose an overlap metric. For ranking, define the candidate set and explain which items were never shown. For data pipelines, reproduce a total after a retry.

Scientific responsibility is cross-cutting, not a final optional unit. For every path, state who and what the data represent, what evidence is missing, and how a conclusion might fail under changed conditions. Use the concept index to revisit prerequisites rather than memorizing method names.

<a id="part-5"></a>

## Related articles

- [Mathematical Foundations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations)
- [Probability and Statistical Inference](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics)
- [Computational Foundations and Programming](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computational-Foundations)
- [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization)
- [Scientific Method and Research Design](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design)
- [Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning)
- [Natural Language Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing)
- [Computer Vision](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computer-Vision)
- [Recommender Systems](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Recommender-Systems)
- [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing)
- [Concept Encyclopedia](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Concept-Encyclopedia)

<a id="part-6"></a>

## References

- ACM Data Science Task Force (2021). *Computing Competencies for Undergraduate Data Science Curricula*. [DOI](https://doi.org/10.1145/3453538)

[↑ Back to top](#wiki-top)
