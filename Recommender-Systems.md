<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sistemas-de-Recomenda%C3%A7%C3%A3o">Português</a></p>

*Preferences, representations and ranked decisions*

[Problem formulation](#part-1) · [Feedback and representation](#part-2) · [Principal families of methods](#part-3) · [Similarity and latent factors](#part-4) · [Retrieval, ranking and evaluation](#part-5) · [Worked example: ranking books](#part-6) · [Scientific and practical limitations](#part-7) · [Measure exposure alongside relevance](#part-8) · [References](#part-9)

<a id="part-1"></a>

## Problem formulation

A recommender system selects and orders items for a user or context from a potentially large collection. It differs from ordinary classification because the decision typically concerns a list of competing alternatives, and relevant outcomes depend on exposure, context and preferences. Applications include books, products, educational materials and scientific literature.

Let $U$ be a set of users, $I$ a set of items, $c$ a context and $s(u,i,c)$ a score. Given an eligible candidate set $C(u,c)\subseteq I$, a basic top $K$ rule orders candidates by score and returns the first $K$. In practice, eligibility constraints, diversity, freshness and other objectives may change the ordering. A score is not necessarily a calibrated probability or a measure of causal benefit.

<a id="part-2"></a>

## Feedback and representation

Explicit feedback includes ratings and stated preferences. Implicit feedback includes clicks, reading time, purchases and other observed interactions. An absent interaction is usually not evidence of dislike: the user may never have seen the item. Exposure and position therefore influence the data used to learn preferences. The user–item matrix is often sparse, and a learning objective should distinguish missing observations from measured negative responses.

<a id="part-3"></a>

## Principal families of methods

| Family | Main signal | Main limitation |
|---|---|---|
| Popularity | Aggregate interaction counts | Weak personalization, exposure bias |
| Content-based | Item attributes and user profiles | Feature quality, narrow recommendation scope |
| Collaborative filtering | Similarity of interaction histories | Sparsity and cold start |
| Latent factor models | Learned user and item representations | Requires interaction data; interpretation is limited |
| Contextual and sequential | Time, context and interaction order | Distribution change and temporal leakage |
| Hybrid, neural and graph models | Multiple signals or relational structure | Complexity, evaluation and computational cost |

These categories overlap. A neural model can be collaborative, content-based or hybrid; a sequential model can employ either latent factors or attention. A more complex architecture is not automatically a better recommendation rule.

Content-based filtering matches item attributes to a representation of a user or context. Collaborative filtering uses patterns of interactions across users and items, so that preferences inferred from other interactions can inform a ranking even without explicit item attributes. The distinction is about the information used, not a particular similarity function or model architecture.

<a id="part-4"></a>

## Similarity and latent factors

Cosine similarity compares the directions of two nonzero vectors.

$$
\cos(a,b)=\frac{a^\top b}{\|a\|_2\|b\|_2}.
$$

**Where:**

- $a$: first object vector.
- $b$: second object vector.
- $a^\top b$: dot product.
- $\|a\|_2$: Euclidean length of a.
- $\|b\|_2$: Euclidean length of b.
- $\cos(a,b)$: cosine similarity, defined for nonzero vectors.

The value is undefined for a zero-norm vector. In content-based recommendation, vectors can represent item attributes; in collaborative filtering, they can represent interaction patterns. Sparse shared observations make similarity estimates unstable, and a raw similarity is not necessarily a probability.

A factor model predicts an explicit rating by combining baseline terms with an interaction.

$$
\widehat r_{ui}=\mu+b_u+b_i+p_u^\top q_i,
$$

**Where:**

- $\widehat r_{ui}$: predicted rating.
- $u$: user index.
- $i$: item index.
- $\mu$: global intercept.
- $b_u$: user bias.
- $b_i$: item bias.
- $p_u$: user latent vector.
- $q_i$: item latent vector.
- $p_u^\top q_i$: latent interaction.

One way to fit the model is to minimize the regularized squared error.

$$
\min\sum_{(u,i)\in\Omega}(r_{ui}-\widehat r_{ui})^2+\lambda\left(\sum_u(\|p_u\|_2^2+b_u^2)+\sum_i(\|q_i\|_2^2+b_i^2)\right).
$$

**Where:**

- $\Omega$: user–item pairs with observed ratings.
- $u$: user index.
- $i$: item index.
- $r_{ui}$: observed rating.
- $\widehat r_{ui}$: predicted rating.
- $\lambda\geq0$: weight of the regularization penalty.
- $p_u$: user latent vector.
- $q_i$: item latent vector.
- $b_u$: user bias.
- $b_i$: item bias.

The intercept is not penalized in this formulation. This objective fits observed numerical ratings; implicit feedback and ranking often require different objectives. Latent coordinates need not correspond to named human preferences (Koren, Bell and Volinsky, 2009).

<a id="part-5"></a>

## Retrieval, ranking and evaluation

At scale, retrieving a manageable candidate set and then ranking it is a common design. If retrieval leaves a relevant item out of the candidate set, the ranking stage cannot place it in the final list. Evaluation should specify the candidate universe, eligibility filters, feedback definition, time horizon, and whether negatives are sampled. Results obtained from different candidate pools may not be directly comparable.

Precision and recall assess the same list against the relevance judgments in the evaluation protocol.

$$
\mathrm{Precision@K}=\frac{|A_K\cap G|}{K},\qquad
\mathrm{Recall@K}=\frac{|A_K\cap G|}{|G|}.
$$

**Where:**

- $K$: number of distinct recommendations.
- $A_K$: set of recommendations.
- $G$: set of relevant items, nonempty for recall.
- $A_K\cap G$: relevant recommendations.
- $|\cdot|$: number of items in a set.

These formulas assume the list has length $K>0$; shorter lists need an explicit convention. To reward higher ranks, define discounted cumulative gain with nonnegative graded relevance $g_j$,

$$
DCG@K=\sum_{j=1}^{K}\frac{2^{g_j}-1}{\log_2(j+1)},\qquad NDCG@K=\frac{DCG@K}{IDCG@K},
$$

**Where:**

- $j$: rank starting at 1.
- $K$: ranking cutoff.
- $g_j$: relevance grade at rank j.
- $DCG@K$: discounted cumulative gain through K.
- $IDCG@K$: gain of the ideal order under the same judgments.
- $NDCG@K$: ratio of actual to ideal gain, when ideal gain is positive.

A zero ideal gain requires a reporting convention. NDCG depends on the gain and discount choices; it is not a complete measure of user welfare.

<a id="part-6"></a>

## Worked example: ranking books

Consider an illustrative list of three recommendations $(A,B,C)$ and a judged relevant set $G=\{A,C,D\}$. Then precision and recall at three are both $2/3$. With binary gains, the ranking has $DCG@3=1+0+1/2=1.5$. The ideal ordering has $IDCG@3=1+1/\log_2(3)+1/2\approx2.13093$, so $NDCG@3\approx0.704$. If the order changes to $(A,C,B)$, precision and recall remain unchanged but NDCG rises to approximately $0.765$ because the second relevant item moves from third to second position. All labels are synthetic and fully specified for teaching; real logs rarely provide complete relevance judgments. If D is never retrieved as a candidate, recall at three cannot exceed 2/3 for this relevant set. Moving C ahead of B improves NDCG@3 but cannot recover D. Swapping A and C leaves the score unchanged because both have the same gain.

<a id="part-7"></a>

## Scientific and practical limitations

Cold start arises when new users or items have insufficient interaction history. Content attributes, explicit preferences and carefully selected non-personalized baselines can help, but may introduce other biases. Historical popularity can reinforce existing exposure; optimizing short-term clicks can conflict with long-term usefulness, novelty or diversity. Coverage measures catalog representation, diversity measures dissimilarity within or across lists (depending on definition), and novelty measures unfamiliarity under a declared reference. These measures should be reported with their exact definitions and trade-offs.

Offline evaluation is a test of performance under a specified observational protocol, not a causal estimate of the effect of showing recommendations. Time-ordered splits can reduce look-ahead leakage, but do not remove exposure bias. Online randomized experiments may estimate causal effects under their design assumptions and appropriate safeguards. See [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation) for general selection and leakage principles. Privacy, explainability and stakeholder effects remain separate dimensions of evaluation (Ricci, Rokach and Shapira, 2022).

<a id="part-8"></a>

## Measure exposure alongside relevance

Two systems can achieve similar ranking scores while exposing very different catalogs. If ten users each receive five items and only eight distinct items appear from 100 eligible titles, catalog coverage is 8%. Compare this with popularity concentration. Unexposed titles have fewer opportunities to receive feedback, which can reinforce their exclusion in later training rounds.

Continue with [Model Validation and Evaluation](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation).

## Study materials

- **Technical guide** · [12_metricas_ranking.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/12_metricas_ranking.pdf)
- **Practice notebook** · [12_metricas_ranking.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/12_metricas_ranking.ipynb)

<a id="part-9"></a>

## References

- Ricci, Rokach and Shapira (eds.) (2022). *Recommender Systems Handbook*. [DOI](https://doi.org/10.1007/978-1-0716-2197-4).
- Koren, Bell and Volinsky (2009). Matrix factorization techniques for recommender systems. *Computer*, 42(8), 30–37. [DOI](https://doi.org/10.1109/MC.2009.263).

[↑ Back to top](#wiki-top)
