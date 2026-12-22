<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning">English</a></p>

*Objetivos de aprendizagem, famílias de modelos e generalização*

## Risco empírico e regularização

O aprendizado supervisionado estima um mapeamento de entradas para alvos observados; o não supervisionado busca estrutura sem rótulos específicos da tarefa. O aprendizado semissupervisionado utiliza observações rotuladas e não rotuladas sob hipóteses adicionais. O aprendizado por reforço estuda decisões sequenciais com recompensas e dinâmica do ambiente, não apenas classificação supervisionada. O objetivo de aprendizagem deve refletir a população de implantação e a tarefa pretendidas.

Um objetivo supervisionado comum minimiza uma perda média amostral mais uma penalidade de complexidade Ω, ponderada por λ≥0. O risco populacional é uma esperança sobre dados futuros; minimizar apenas o risco empírico não implica minimizar essa esperança. A regularização codifica uma preferência entre funções e pode reduzir variância de estimação ao custo de viés.

$$
\hat f\in\arg\min_{f\in\mathcal F}\left[\frac1n\sum_{i=1}^n\ell(y_i,f(x_i))+\lambda\Omega(f)\right]
$$

**Onde:**

- $\hat f$ é uma das regras da classe $\mathcal{F}$ que minimiza a expressão.
- Em cada um dos $n$ exemplos de treino, $\ell$ compara a resposta observada $y_i$ com a previsão $f(x_i)$ para a entrada $x_i$.
- $\lambda$ determina o peso da penalização $\Omega(f)$.

## Famílias de modelos e compromissos

Ensembles combinam previsões de vários modelos. Bagging e boosting diferem na forma como os modelos aprendem com os dados.

A regressão linear usa um preditor linear aditivo; a regressão logística aplica a inversa da função logit (função logística) ao preditor linear $\eta=\beta_0+\boldsymbol{x}^{\mathsf{T}}\boldsymbol{\beta}$ para modelar probabilidades binárias: $p=1/(1+e^{-\eta})$. Equivalentemente, a função de ligação logit é $\mathrm{logit}(p)=\ln(p/(1-p))=\eta$.

**Onde:** $\beta_0$ é o intercepto. A transposição $\mathsf{T}$ transforma o vetor de atributos $\boldsymbol{x}$ em uma linha para que o produto com o vetor de coeficientes $\boldsymbol{\beta}$ resulte em uma soma ponderada. $\eta$ é o logaritmo das chances e $p$ é a probabilidade do evento.

Árvores particionam recursivamente o espaço de atributos, permitindo interações e não linearidades, mas com possível variância elevada. Bagging combina estimativas ajustadas em dados reamostrados; florestas aleatórias também aleatorizam a seleção de atributos. Boosting constrói sequencialmente um conjunto aditivo para melhorar uma perda.

Métodos de kernel representam similaridade em um espaço de atributos induzido. Métodos de vizinhos próximos dependem criticamente da escala, distância e dimensionalidade.

Métodos de agrupamento exigem uma noção de estrutura. K-means minimiza distâncias euclidianas quadráticas intragrupo e favorece grupos compactos sob sua geometria; métodos de densidade usam densidade de vizinhança e podem marcar pontos como ruído. Um agrupamento não é automaticamente uma classe real. Avalie estabilidade, sensibilidade ao pré-processamento e relevância para a pergunta científica, em vez de tratar uma métrica interna como verdade de referência.

![A silhueta do K-means cai de 0,20 para 0,16 à medida que k aumenta](https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/silhouette-euclidean.pt-BR.svg)

*Figura 1 — Dois grupos obtêm a maior silhueta entre as cinco soluções euclidianas testadas. Mesmo esse valor sugere pouca separação.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/cardiovascular_patient_segmentation/outputs/figures/pt-BR/silhouette_euclidean.json).

## Exemplo resolvido: escores logísticos

Considere um modelo hipotético com logaritmo das chances η=−2+0,5x. Em x=4 o escore é zero e a probabilidade estimada é 0,5. Aumentar x em uma unidade multiplica as chances modeladas por exp(0,5)≈1,65, não a probabilidade por 1,65. Em x=5 a probabilidade é aproximadamente 0,622. O significado depende das unidades e especificação; calibração, representatividade e confundimento são questões distintas. Um coeficiente de regressão não é automaticamente efeito causal. Em x=8 e x=9, o mesmo aumento unitário altera a probabilidade de aproximadamente 0,881 para 0,924. O multiplicador das chances permanece igual, mas a diferença de probabilidade é menor.

$$
p(x)=\frac{1}{1+e^{-(-2+0.5x)}}
$$

**Onde:**

- $x$ é o preditor e $p(x)$ é a probabilidade estimada do evento.
- O intercepto vale $-2$ e cada unidade adicional de $x$ acrescenta 0,5 ao logaritmo das chances.
- $e$ é a base do logaritmo natural.

## Interprete a curva de aprendizagem

Compare os erros de treino e validação com amostras crescentes sob o mesmo desenho amostral. Erro baixo no treino e muito maior na validação sugere testar regularização mais forte ou observações mais representativas. Quando ambos permanecem altos, confira rótulos e representação antes de aumentar a complexidade. Nenhum padrão isolado identifica a causa.

Continue em [Interpretabilidade de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Interpretabilidade-de-Modelos).

## Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Matem%C3%A1ticos)
- [Seleção de Métodos e Interpretação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sele%C3%A7%C3%A3o-de-M%C3%A9todos-e-Interpreta%C3%A7%C3%A3o)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo)

## Materiais de estudo

- **Guia técnico** · [07_regressao_logistica.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/07_regressao_logistica.pdf)
- **Notebook prático** · [07_regressao_logistica.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/07_regressao_logistica.ipynb)

## Referências

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Voltar ao topo](#wiki-top)
