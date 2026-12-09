<a id="wiki-top"></a>

<div align="center">

# Learning Paths

*Competencies and prerequisite relationships*

</div>

---

### Foundational competencies

Begin with mathematical representation, probability and computational reasoning. A learner should be able to distinguish an observation from a variable, express a linear transformation, reason about conditional probabilities, explain a sample statistic and design a testable algorithm. These topics reinforce one another: vector operations express datasets, probability describes uncertainty, and programming implements the calculations. Work with small examples that can be verified manually before using automated methods.

Progress is demonstrated by explaining assumptions and deriving a result, not by completing a fixed number of tutorials. A useful self-assessment is to compute a conditional probability from a contingency table, implement a mean with explicit missing-value handling and explain how a change of units affects a distance-based procedure.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Analytical competencies

Combine measurement, exploratory analysis, data modeling and scientific design. Explain the unit of analysis, detect a join that duplicates observations, compare rates with consistent denominators and distinguish prediction from causal identification. Then formulate a simple model, choose a loss and evaluation protocol, inspect residuals and quantify uncertainty. A valid negative result is preferable to an impressive score obtained from a contaminated evaluation.

The dependency graph is conceptual rather than a rigid schedule. A learner who already knows calculus may study probability and database design concurrently. Causal analysis benefits from statistical inference and research design; predictive modeling benefits from mathematical optimization, data preparation and independent validation.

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

Arrows indicate useful conceptual prerequisites, not mandatory course order. The table below provides a text alternative and includes parallel study paths.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Specialized paths and self-assessment

| Path | Prerequisites | Evidence of competence |
|---|---|---|
| Statistical analysis | Probability, measurement, research design | Justify an estimand and uncertainty interval |
| Predictive modeling | Mathematics, programming, data preparation | Compare a baseline with a validated model |
| Language and text | Programming, probability, ML | Evaluate a text representation and task-specific errors |
| Deep learning and vision | Linear algebra, derivatives, ML | Explain a gradient and image-task metric |
| Recommendation | ML, probability, data models | Evaluate rankings with a meaningful candidate set |
| Data engineering | Programming, databases | Demonstrate integrity under partitioning and retries |

Scientific responsibility is cross-cutting, not a final optional unit. For every path, state who and what the data represent, what evidence is missing, and how a conclusion might fail under changed conditions. Use the concept index to revisit prerequisites rather than memorizing method names.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Related articles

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

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### References

- ACM Data Science Task Force (2021). *Computing Competencies for Undergraduate Data Science Curricula*. [Source](https://doi.org/10.1145/3453538)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>
