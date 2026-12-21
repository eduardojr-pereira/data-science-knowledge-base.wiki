<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/IA-Generativa-e-Grandes-Modelos-de-Linguagem">Português</a></p>

*Where does the evidence for an answer come from?*

## From tokens to answers

An autoregressive language model assigns probabilities to the next token given the context and preceding tokens. A token can represent part of a word. The probability of a sequence follows the chain rule. Here $c$ includes the question and any retrieved material.

$$
P(x_{1:T}\mid c)=\prod_{t=1}^{T}P(x_t\mid x_{<t},c)
$$

Attention combines information across positions. Decoding determines how the next token is selected. A probable continuation can contain an outdated figure. Reducing sampling variability can make the same error recur consistently.

## Trace a retrieval failure

Imagine two fictional course guides. The 2024 edition sets a 20-hour requirement and the 2025 edition sets 24 hours. A reader asks about 2025. Split the guides into passages that retain the edition, section and source. Retrieve candidates, check their dates and provide the selected passages to the generator.

If only 2024 was retrieved, investigate indexing and filters. If both editions were supplied but the answer says 20 hours, inspect how the generator selected evidence. If no relevant passage is available, explicitly report the gap. A citation to the correct document is insufficient if its passage contradicts the answer.

## Evaluate each stage

In a synthetic test of 20 answerable questions, retrieval finds a supporting passage for 16. Twelve of those responses are correct and supported. Retrieval success is 80%, conditional success is 75% and end-to-end supported success is 60%. Also test unanswerable questions separately and count unsupported answers. Keep the corpus version, retrieval depth and scoring rubric fixed across comparisons.

## Related articles

[Natural Language Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing) · [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning) · [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

## Study materials

- **Technical guide** · [15_rag.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/reference_materials/15_rag.pdf)
- **Practice notebook** · [15_rag.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/15_rag.ipynb)

## References

- Lewis et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- Vaswani et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

[↑ Back to top](#wiki-top)
