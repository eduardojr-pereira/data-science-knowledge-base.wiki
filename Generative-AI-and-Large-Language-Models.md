<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/IA-Generativa-e-Grandes-Modelos-de-Linguagem">Português</a></p>

*Where does the evidence for an answer come from?*

## From tokens to answers

An autoregressive language model assigns probabilities to the next token given the context and preceding tokens. A token can represent part of a word. The probability of a sequence follows the chain rule. Here $c$ includes the question and any retrieved material.

$$
P(x_{1:T}\mid c)=\prod_{t=1}^{T}P(x_t\mid x_{1:t-1},c)
$$

**Where:**

- $x_{1:T}$: sequence of T tokens.
- $T$: sequence length.
- $t$: token position.
- $x_t$: token at position t.
- $c$: conditioning context.
- $x_{1:t-1}$: preceding tokens, empty at t=1.
- $P$: probability operator.
- $\prod$: product of conditional probabilities.

Attention combines information across positions. Decoding determines how the next token is selected. A probable continuation can contain an outdated figure. Reducing sampling variability can make the same error recur consistently.

## Trace a retrieval failure

In retrieval-augmented generation (RAG), a search step supplies passages that the model can use to answer a question.

Imagine two fictional course guides. The 2024 edition sets a 20-hour requirement and the 2025 edition sets 24 hours. A reader asks about 2025. Split the guides into passages that retain the edition, section and source. Retrieve candidates, check their dates and provide the selected passages to the generator.

The 2025 guide requires 24 hours. If retrieval returns only the 2024 edition, check the index and the year filter. If the model receives both editions and answers “20 hours,” check which passage it used. If neither passage supports an answer, state what information is missing. A citation helps the reader only when the cited passage supports the claim.

<a id="evaluate-evidence"></a>

## Evaluate each stage

In a synthetic test of 20 answerable questions, retrieval finds a supporting passage for 16. Twelve of those responses are correct and supported. Retrieval success is 80%, conditional success is 75% and end-to-end supported success is 60%. Also count unsupported answers. Keep the corpus version, retrieval depth and scoring rubric fixed across comparisons.

Ask how many hours the 2026 edition requires. Neither guide covers that year. Score an explicit statement of insufficient evidence as a correct abstention. Report the abstention rate on unanswerable questions separately from the 20 answerable cases.

Of the 20 answerable questions, inspect the four with retrieved evidence but unsuccessful answers separately from the four without retrieved evidence. The first group calls for checking passage use and scoring; the second calls for checking corpus coverage, indexing and retrieval. A factually correct answer without retrieved support does not count as supported success under this rubric. In a separate set of five unanswerable questions, four appropriate abstentions and one unsupported assertion yield an 80% abstention rate. Always abstaining would score 100% on that set but zero supported success on the answerable set.

## Related articles

[Natural Language Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing) · [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning) · [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

## Study materials

- **Technical guide** · [15_rag.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/reference_materials/15_rag.pdf)
- **Practice notebook** · [15_rag.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/15_rag.ipynb)

## References

- Lewis et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- Vaswani et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

[↑ Back to top](#wiki-top)
