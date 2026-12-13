<a id="wiki-top"></a>

<p align="right"><em>Objetivos de aprendizagem, famílias de modelos e generalização</em></p>

---

### Risco empírico e regularização

O aprendizado supervisionado estima um mapeamento de entradas para alvos observados; o não supervisionado busca estrutura sem rótulos específicos da tarefa. O aprendizado semissupervisionado utiliza observações rotuladas e não rotuladas sob hipóteses adicionais. O aprendizado por reforço estuda decisões sequenciais com recompensas e dinâmica do ambiente, não apenas classificação supervisionada. O objetivo de aprendizagem deve refletir a população de implantação e a tarefa pretendidas.

Um objetivo supervisionado comum minimiza uma perda média amostral mais uma penalidade de complexidade Ω, ponderada por λ≥0. O risco populacional é uma esperança sobre dados futuros; minimizar apenas o risco empírico não implica minimizar essa esperança. A regularização codifica uma preferência entre funções e pode reduzir variância de estimação ao custo de viés.

$$
\hat f\in\arg\min_{f\in\mathcal F}\left[\frac1n\sum_{i=1}^n\ell(y_i,f(x_i))+\lambda\Omega(f)\right]
$$

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Famílias de modelos e compromissos

A regressão linear usa um preditor linear aditivo; a regressão logística aplica a inversa da função logit (função logística) ao preditor linear $\eta=\beta_0+\boldsymbol{x}^{\mathsf{T}}\boldsymbol{\beta}$ para modelar probabilidades binárias: $p=1/(1+e^{-\eta})$. Equivalentemente, a função de ligação logit é $\operatorname{logit}(p)=\ln(p/(1-p))=\eta$. Árvores particionam recursivamente o espaço de atributos, permitindo interações e não linearidades, mas com possível variância elevada. Bagging combina estimativas ajustadas em dados reamostrados; florestas aleatórias também aleatorizam a seleção de atributos. Boosting constrói sequencialmente um conjunto aditivo para melhorar uma perda. Métodos de kernel representam similaridade em um espaço de atributos induzido. Métodos de vizinhos próximos dependem criticamente da escala, distância e dimensionalidade.

Métodos de agrupamento exigem uma noção de estrutura. K-means minimiza distâncias euclidianas quadráticas intragrupo e favorece grupos compactos sob sua geometria; métodos de densidade usam densidade de vizinhança e podem marcar pontos como ruído. Um agrupamento não é automaticamente uma classe real. Avalie estabilidade, sensibilidade ao pré-processamento e relevância para a pergunta científica, em vez de tratar uma métrica interna como verdade de referência.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: escores logísticos

Considere um modelo hipotético com logaritmo das chances η=−2+0,5x. Em x=4 o escore é zero e a probabilidade estimada é 0,5. Aumentar x em uma unidade multiplica as chances modeladas por exp(0,5)≈1,65, não a probabilidade por 1,65. Em x=5 a probabilidade é aproximadamente 0,622. O significado depende das unidades e especificação; calibração, representatividade e confundimento são questões distintas. Um coeficiente de regressão não é automaticamente efeito causal.

$$
p(x)=\frac{1}{1+e^{-(-2+0.5x)}}
$$

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Matem%C3%A1ticos)
- [Seleção de Métodos e Interpretação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sele%C3%A7%C3%A3o-de-M%C3%A9todos-e-Interpreta%C3%A7%C3%A3o)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [Fonte](https://doi.org/10.1007/978-3-031-38747-0)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [Fonte](https://doi.org/10.1017/9781108679930)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
