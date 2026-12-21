<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Processamento-de-Linguagem-Natural">Português</a></p>

*Text representation, sequence models and evaluation*

## Linguistic structure and representation

Language encodes meaning through form, context, composition and conventions. Tokenization maps text into units such as words, characters or subwords; normalization may discard distinctions in case, accents or punctuation. Such choices depend on the task and language. Stemming uses rules to reduce forms, whereas lemmatization targets a dictionary form conditioned on linguistic analysis. Neither guarantees semantic equivalence.

A bag-of-words representation counts tokens and ignores their order. TF–IDF emphasizes terms that are frequent within a document but less widespread across a corpus. For a corpus of N documents and term t occurring in df(t)>0 of them, one simple inverse document frequency is log(N/df(t)); variants differ in smoothing and normalization. Fit the vocabulary and corpus statistics only on appropriate training data. Sparse lexical representations are efficient and interpretable; embeddings instead place tokens or documents in a learned continuous space where distance reflects training objectives.

$$
\mathrm{tfidf}(t,d)=\mathrm{tf}(t,d)\log\frac{N}{df(t)}
$$

## Modeling and evaluation

Language modeling assigns probabilities to token sequences. Compare the probability of the same word after two different prefixes.

Classification assigns labels to documents or spans; sequence labeling assigns labels to positions; retrieval ranks relevant items; generation predicts sequences conditional on context. Language models estimate conditional token distributions. Recurrent architectures maintain state across positions; attention architectures weight interactions among positions. Contextual embeddings allow the same token to be represented differently in different sentences. Likelihood or fluency does not establish truth, semantic faithfulness or safe behavior.

Evaluate by task: class-wise precision and recall for classification, span-level matching for extraction, ranked relevance for retrieval, and task-appropriate semantic and factual assessment for generation. Perplexity depends on tokenization and the evaluation distribution; comparisons across incompatible tokenizations may be misleading. Control near-duplicate documents, author and temporal overlap, language variation and annotation ambiguity. Report performance by relevant subgroups instead of relying only on an aggregate.

## Worked example: lexical evidence

In a synthetic corpus of 10 documents, a term occurs in 2 documents and appears 3 times in one of them. Using raw count and natural logarithm, its TF–IDF weight in that document is 3 log(5)≈4.83. A term occurring in all 10 documents gets zero inverse document frequency under this unsmoothed definition. The result expresses a corpus-relative statistic, not semantic importance: negation, quotation and irony can reverse meaning without changing the count of a key term.

To reproduce 4.83, check whether the implementation smooths document frequencies, adds a constant to IDF or normalizes the document vector. For example, replacing 10/2 with 11/3 changes the logarithm even before normalization.

## Test a minimal pair

Compare “the service was good” with “the service was never good”. Both reviews contain “good” once. Which word changes the meaning? A preprocessing rule that drops “never” can make the inputs identical. Inspect the tokens before comparing a lexical baseline with a contextual encoder. Keep paraphrases of the same review in the same split.

Continue with [Generative AI and Large Language Models](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Generative-AI-and-Large-Language-Models).

## Related articles

- [Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning)
- [Deep Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning)
- [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation)

## Study materials

- **Technical guide** · [06_bow_tfidf_ngramas.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/reference_materials/06_bow_tfidf_ngramas.pdf)
- **Practice notebook** · [06_bow_tfidf_ngramas.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/06_bow_tfidf_ngramas.ipynb)

**Further study** · [12_transformers_atencao_bert.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/12_transformers_atencao_bert.ipynb)

## References

- Jurafsky, D.; Martin, J. H. *Speech and Language Processing*. 3rd ed., online draft of 19 August 2026 (accessed 9 December 2026). [web.stanford.edu](https://web.stanford.edu/~jurafsky/slp3/)

[↑ Back to top](#wiki-top)
