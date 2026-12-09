<a id="wiki-top"></a>

<div align="center">

# Validação e Avaliação de Modelos

*Generalização, seleção e avaliação científica*

</div>

---

### Finalidade e população-alvo

Um modelo preditivo é útil na medida em que seu desempenho se transfere às situações para as quais foi concebido. Validação é o processo de estimar essa transferência com evidências não utilizadas no ajuste ou na seleção. A avaliação é mais abrangente: define população-alvo, perdas, limiares de decisão, incerteza e consequências práticas do uso do modelo.

Sejam $X$ os preditores, $Y$ o desfecho e $f$ uma regra de predição. Para uma distribuição-alvo $P$, o risco preditivo esperado sob a perda $L$ é

$$
R_P(f)=\mathbb{E}_{(X,Y)\sim P}[L(Y,f(X))].
$$

Uma amostra de teste independente e representativa de tamanho $n$ estima esse risco por $\widehat R(f)=n^{-1}\sum_{i=1}^n L(y_i,f(x_i))$. A estimativa é condicional à regra ajustada e ao desenho amostral; um conjunto de teste de outra população não demonstra generalização à população pretendida.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Particionamento e vazamento de dados

A unidade de independência é determinada pelo problema científico, e não pelo número de linhas. Medidas repetidas de pacientes, domicílios, transações da mesma conta e janelas temporais sobrepostas podem apresentar dependência. Se a aplicação pretende prever observações futuras, o treinamento deve anteceder temporalmente a avaliação. Se pretende prever novos pacientes, medidas de um mesmo paciente não devem aparecer nos dois lados da divisão.

| Desenho | Apropriado quando | Limitação principal |
|---|---|---|
| Holdout aleatório | Observações independentes e permutáveis | Pode ser instável em amostras pequenas |
| Divisão estratificada | O equilíbrio de classes importa e as observações são permutáveis | Não resolve dependência entre grupos |
| Divisão por grupos | Novos grupos são a unidade de aplicação | Poucos grupos podem limitar a precisão |
| Divisão cronológica | Desfechos futuros são o alvo da aplicação | Mudanças temporais podem tornar períodos antigos pouco representativos |
| Validação cruzada aninhada | Ajuste de hiperparâmetros e estimação de desempenho precisam ser separados | Custo computacional; escores externos não são independentes |

O vazamento de dados (data leakage) ocorre quando informações indisponíveis no momento da predição ou reservadas para avaliação influenciam o ajuste ou a seleção do modelo. Ajustar imputação, normalização, seleção de atributos, sobreamostragem ou codificação pelo alvo antes do particionamento pode provocar vazamento. Cada transformação aprendida deve ser ajustada na partição de treinamento correspondente e aplicada à partição de validação sem novo ajuste. Operações determinísticas podem anteceder a divisão somente se suas entradas não transmitirem informação indevida.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Validação cruzada e seleção

Na validação cruzada com $K$ partições, dividem-se os dados em subconjuntos disjuntos $I_1,\ldots,I_K$. Ajusta-se uma regra $f^{(-k)}$ sem a partição $k$ e avalia-se nessa partição. Uma estimativa ponderada pelo número de observações é

$$
\widehat R_{CV}=\frac{1}{n}\sum_{k=1}^{K}\sum_{i\in I_k}L(y_i,f^{(-k)}(x_i)).
$$

A expressão diz respeito ao procedimento de treinamento com o tamanho amostral de cada partição, e não necessariamente ao modelo exato reajustado com todas as observações. Os escores compartilham observações de treinamento; tratá-los como réplicas independentes subestima ou caracteriza inadequadamente a incerteza.

Selecionar o menor erro de validação entre muitas configurações pode provocar sobreajuste ao próprio critério de seleção (Cawley e Talbot, 2010). A validação cruzada aninhada enfrenta esse problema selecionando todos os hiperparâmetros dentro de cada partição externa de treinamento por meio de validação interna. A partição externa de teste é usada apenas para avaliar o pipeline resultante. Para um ajuste final de produção, retreina-se segundo um procedimento de seleção definido separadamente com os dados de desenvolvimento disponíveis. Um holdout final intocado pode fornecer uma estimativa independente adicional; se usado no ajuste de decisões, deixa de ser intocado.

A reamostragem constrói amostras ou partições repetidas dos dados observados para estudar um procedimento. A validação cruzada usa subconjuntos reservados para estimar desempenho preditivo, enquanto o bootstrap não paramétrico usual sorteia observações com reposição para aproximar a variabilidade amostral sob hipóteses adequadas. Nenhum deles substitui uma amostra externa de outra população-alvo.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Métricas e limiares de decisão

Em regressão, o erro absoluto está nas unidades do alvo; o erro quadrático atribui maior peso a grandes desvios. Em classificação, a matriz de confusão depende do limiar. Com verdadeiros positivos $TP$, falsos positivos $FP$, falsos negativos $FN$ e verdadeiros negativos $TN$,

$$
\mathrm{Precision}=\frac{TP}{TP+FP},\qquad \mathrm{Recall}=\frac{TP}{TP+FN}.
$$

Denominadores iguais a zero exigem uma convenção explícita de apresentação. A acurácia pode ser enganosa quando as classes são desbalanceadas. Métricas de ranking avaliam ordenação; calibração avalia se probabilidades previstas correspondem a frequências observadas. Uma propriedade não implica a outra. Para probabilidades previstas $p_i$ de desfechos binários, o escore de Brier é $n^{-1}\sum_i(p_i-y_i)^2$; valores menores são preferíveis, mas a métrica reflete tanto calibração quanto propriedades relacionadas à discriminação.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: triagem com classes desbalanceadas

Considere uma amostra sintética de avaliação de 100 pessoas, das quais 10 apresentam a condição-alvo. Um modelo identifica oito verdadeiros positivos, produz 12 falsos positivos, deixa de identificar dois positivos e identifica corretamente 78 negativos.

| Quantidade | Cálculo | Resultado |
|---|---|---:|
| Acurácia | $(8+78)/100$ | 86% |
| Precisão | $8/(8+12)$ | 40% |
| Sensibilidade | $8/(8+2)$ | 80% |
| Especificidade | $78/(78+12)$ | 86,67% |

Uma regra sempre negativa alcança 90% de acurácia, mas sensibilidade nula. Assim, o modelo de menor acurácia pode ser preferível quando deixar de detectar um positivo tem consequências relevantes. O exemplo não demonstra utilidade clínica: população pretendida, calibração, confirmação posterior, restrições de capacidade e danos devem ser avaliados separadamente. Os números são ilustrativos, não resultados de um estudo médico.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Incerteza, mudança de distribuição e comunicação

Um relatório de avaliação deve declarar unidade de análise, população-alvo, lógica de particionamento, referência de comparação, definição das métricas, método de incerteza e decisões informadas pela validação. Intervalos de confiança requerem pressupostos compatíveis com o processo amostral; a reamostragem bootstrap de linhas individuais é inadequada quando a dependência precisa ser preservada no nível de grupo. O desempenho pode mudar quando variam a distribuição dos preditores, a prevalência do desfecho ou a relação entre preditores e desfechos. Monitoramento e reavaliação são distintos de demonstrar validade geral.

A validação não demonstra um efeito causal do uso do modelo. Estabelecer que uma intervenção melhora desfechos pode requerer desenho de pesquisa separado. Para recomendações ordenadas, consulte [Sistemas de Recomendação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Recommender-Systems-pt-BR).

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- James et al. (2023). *An Introduction to Statistical Learning: with Applications in Python*. [DOI](https://doi.org/10.1007/978-3-031-38747-0).
- Cawley e Talbot (2010). On over-fitting in model selection and subsequent selection bias in performance evaluation. [JMLR](https://jmlr.csail.mit.edu/papers/v11/cawley10a.html).

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
