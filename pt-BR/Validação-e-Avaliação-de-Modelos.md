<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Validation">English</a></p>

*Generalização, seleção e avaliação científica*

[Finalidade e população-alvo](#part-1) · [Particionamento e vazamento de dados](#part-2) · [Validação cruzada e seleção](#part-3) · [Métricas e limiares de decisão](#part-4) · [Exemplo resolvido: triagem com classes desbalanceadas](#part-5) · [Incerteza, mudança de distribuição e comunicação](#part-6) · [Leia uma tabela de calibração](#part-7) · [Referências](#part-8)

<a id="part-1"></a>

## Finalidade e população-alvo

Um modelo preditivo é útil na medida em que seu desempenho se transfere às situações para as quais foi concebido. Validação é o processo de estimar essa transferência com evidências não utilizadas no ajuste ou na seleção. A avaliação é mais abrangente: define população-alvo, perdas, limiares de decisão, incerteza e consequências práticas do uso do modelo.

O risco preditivo é a perda média esperada para uma nova observação da população-alvo.

$$
R_P(f)=\mathbb{E}_{(X,Y)\sim P}[L(Y,f(X))].
$$

**Onde:**

- $R_P(f)$: perda esperada sob a distribuição-alvo P.
- $P$: distribuição conjunta alvo.
- $X$: preditores.
- $Y$: desfecho.
- $f$: regra de previsão.
- $f(X)$: previsão.
- $L$: função de perda.
- $\mathbb E$: operador de esperança.

Uma amostra de teste independente e representativa de tamanho $n$ estima esse risco por $\widehat R(f)=n^{-1}\sum_{i=1}^n L(y_i,f(x_i))$. A estimativa é condicional à regra ajustada e ao desenho amostral; um conjunto de teste de outra população não demonstra generalização à população pretendida.

<a id="part-2"></a>

## Particionamento e vazamento de dados

A unidade de independência é determinada pelo problema científico, e não pelo número de linhas. Medidas repetidas de pacientes, domicílios, transações da mesma conta e janelas temporais sobrepostas podem apresentar dependência. Se a aplicação pretende prever observações futuras, o treinamento deve anteceder temporalmente a avaliação. Se pretende prever novos pacientes, medidas de um mesmo paciente não devem aparecer nos dois lados da divisão.

| Desenho | Apropriado quando | Limitação principal |
|---|---|---|
| Holdout aleatório | Observações independentes e permutáveis | Pode ser instável em amostras pequenas |
| Divisão estratificada | O equilíbrio de classes importa e as observações são permutáveis | Não resolve dependência entre grupos |
| Divisão por grupos | Novos grupos são a unidade de aplicação | Poucos grupos podem limitar a precisão |
| Divisão cronológica | Desfechos futuros são o alvo da aplicação | Mudanças temporais podem tornar períodos antigos pouco representativos |
| Validação cruzada aninhada | Ajuste de hiperparâmetros e estimação de desempenho precisam ser separados | Custo computacional; escores externos não são independentes |

O vazamento de dados (data leakage) ocorre quando informações indisponíveis no momento da predição ou reservadas para avaliação influenciam o ajuste ou a seleção do modelo. Ajustar imputação, normalização, seleção de atributos, sobreamostragem ou codificação pelo alvo antes do particionamento pode provocar vazamento. Cada transformação aprendida deve ser ajustada na partição de treinamento correspondente e aplicada à partição de validação sem novo ajuste. Operações determinísticas podem anteceder a divisão somente se suas entradas não transmitirem informação indevida.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/leakage-diagnostic.pt-BR.svg" alt="Acurácia na classificação de vinhos para perfis vistos e inéditos" width="720">
</p>

*Figura 1 — Em partições aleatórias, a acurácia chega a 98% nos perfis já vistos e a 58% nos inéditos. O resultado agregado esconde essa diferença.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/wine_data_analysis/outputs/figures/pt-BR/leakage_diagnostic.json).

<a id="part-3"></a>

## Validação cruzada e seleção

Na validação aninhada, um ciclo interno seleciona a configuração e um ciclo externo avalia todo o procedimento de seleção em observações reservadas.

Na validação cruzada com $K$ partições, dividem-se os dados em subconjuntos disjuntos $I_1,\ldots,I_K$. Ajusta-se uma regra $f^{(-k)}$ sem a partição $k$ e avalia-se nessa partição. Uma estimativa ponderada pelo número de observações é

$$
\widehat R_{CV}=\frac{1}{n}\sum_{k=1}^{K}\sum_{i\in I_k}L(y_i,f^{(-k)}(x_i)).
$$

**Onde:**

- $\widehat R_{CV}$: estimativa de risco por validação cruzada.
- $n$: número de observações.
- $K$: número de partes.
- $k$: índice da parte.
- $I_k$: índices das observações da parte k.
- $i$: índice da observação.
- $x_i$: preditores.
- $y_i$: desfecho observado.
- $f^{(-k)}$: modelo treinado sem a parte k.
- $L$: função de perda.

Em cada rodada, o modelo é ajustado nas observações fora do bloco reservado para avaliação. A expressão diz respeito ao procedimento de treinamento com o tamanho amostral do conjunto de treinamento de cada rodada, e não necessariamente ao modelo exato reajustado com todas as observações. Os escores compartilham observações de treinamento; tratá-los como réplicas independentes subestima ou caracteriza inadequadamente a incerteza.

Selecionar o menor erro de validação entre muitas configurações pode provocar sobreajuste ao próprio critério de seleção (Cawley e Talbot, 2010). A validação cruzada aninhada enfrenta esse problema selecionando todos os hiperparâmetros dentro de cada partição externa de treinamento por meio de validação interna. A partição externa de teste é usada apenas para avaliar o pipeline resultante. Para um ajuste final de produção, retreina-se segundo um procedimento de seleção definido separadamente com os dados de desenvolvimento disponíveis. Um holdout final intocado pode fornecer uma estimativa independente adicional; se usado no ajuste de decisões, deixa de ser intocado.

A reamostragem constrói amostras ou partições repetidas dos dados observados para estudar um procedimento. A validação cruzada usa subconjuntos reservados para estimar desempenho preditivo, enquanto o bootstrap não paramétrico usual sorteia observações com reposição para aproximar a variabilidade amostral sob hipóteses adequadas. Nenhum deles substitui uma amostra externa de outra população-alvo.

<a id="part-4"></a>

## Métricas e limiares de decisão

Escolha as métricas de avaliação identificando quais erros importam e quais casos entram em cada denominador.

Em regressão, o erro absoluto está nas unidades do alvo; o erro quadrático atribui maior peso a grandes desvios. Em classificação, a matriz de confusão depende do limiar. Duas razões resumem aspectos distintos do desempenho em um dado limiar.

$$
\mathrm{Precision}=\frac{TP}{TP+FP},\qquad \mathrm{Recall}=\frac{TP}{TP+FN}.
$$

**Onde:**

- $TP$: verdadeiros positivos.
- $FP$: falsos positivos.
- $FN$: falsos negativos.
- $TP+FP$: total de positivos previstos.
- $TP+FN$: total de positivos reais.
- $TN$: verdadeiros negativos, excluídos das duas razões.

Denominadores iguais a zero exigem uma convenção explícita de apresentação. A acurácia pode ser enganosa quando as classes são desbalanceadas. Métricas de ranking avaliam ordenação; calibração avalia se probabilidades previstas correspondem a frequências observadas. Uma propriedade não implica a outra. Para probabilidades previstas $p_i$ e desfechos binários observados $y_i$ (0 ou 1), o escore de Brier é $n^{-1}\sum_i(p_i-y_i)^2$; valores menores são preferíveis, mas a métrica reflete tanto calibração quanto propriedades relacionadas à discriminação.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/roc-curves.pt-BR.svg" alt="Taxa de verdadeiros positivos em função da taxa de falsos positivos" width="720">
</p>

*Figura 2 — No projeto de classificação de tumores mamários, curvas próximas ao canto superior esquerdo indicam boa discriminação. A seleção interna escolheu a SVM nas cinco partições externas, por isso as curvas coincidem.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/pt-BR/roc_curves.json).

<a id="part-5"></a>

## Exemplo resolvido: triagem com classes desbalanceadas

Considere uma amostra sintética de avaliação de 100 pessoas, das quais 10 apresentam a condição-alvo. Um modelo identifica oito verdadeiros positivos, produz 12 falsos positivos, deixa de identificar dois positivos e identifica corretamente 78 negativos.

| Quantidade | Cálculo | Resultado |
|---|---|---:|
| Acurácia | $(8+78)/100$ | 86% |
| Precisão | $8/(8+12)$ | 40% |
| Sensibilidade | $8/(8+2)$ | 80% |
| Especificidade | $78/(78+12)$ | 86,67% |

Uma regra sempre negativa alcança 90% de acurácia, mas sensibilidade nula. Assim, o modelo de menor acurácia pode ser preferível quando deixar de detectar um positivo tem consequências relevantes. O exemplo não demonstra utilidade clínica: população pretendida, calibração, confirmação posterior, restrições de capacidade e danos devem ser avaliados separadamente. Os números são ilustrativos, não resultados de um estudo médico.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/precision-recall-curves.pt-BR.svg" alt="Precisão em função da revocação no projeto de tumores" width="720">
</p>

*Figura 3 — De volta aos dados de tumores, a precisão cai quando a revocação se aproxima de 100%. O procedimento selecionado segue a curva da SVM. Os dados diferem dos 100 casos sintéticos acima.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/pt-BR/precision_recall_curves.json).

<a id="part-6"></a>

## Incerteza, mudança de distribuição e comunicação

Um relatório de avaliação deve declarar unidade de análise, população-alvo, lógica de particionamento, referência de comparação, definição das métricas, método de incerteza e decisões informadas pela validação. Intervalos de confiança requerem pressupostos compatíveis com o processo amostral; a reamostragem bootstrap de linhas individuais é inadequada quando a dependência precisa ser preservada no nível de grupo. O desempenho pode mudar quando variam a distribuição dos preditores, a prevalência do desfecho ou a relação entre preditores e desfechos. Monitoramento e reavaliação são distintos de demonstrar validade geral.

A validação não demonstra um efeito causal do uso do modelo. Estabelecer que uma intervenção melhora desfechos pode requerer desenho de pesquisa separado. Para recomendações ordenadas, consulte [Sistemas de Recomendação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sistemas-de-Recomenda%C3%A7%C3%A3o).

<a id="part-7"></a>

## Leia uma tabela de calibração

Agrupe 100 previsões de avaliação próximas de 0,30. Se a média é 0,30 e ocorrem 18 eventos, a taxa observada fica 12 pontos percentuais abaixo da previsão média. Informe o tamanho do grupo, examine a incerteza e repita em outras faixas. A ordenação pode permanecer idêntica após recalibração enquanto muda o número de casos acima de um limiar fixo.

| Grupo | Previsões | Probabilidade média | Eventos | Frequência observada | Diferença (observada − prevista) |
|---|---:|---:|---:|---:|---:|
| Baixa | 100 | 10% | 12 | 12% | +2 p.p. |
| Intermediária | 100 | 30% | 18 | 18% | −12 p.p. |
| Alta | 100 | 70% | 80 | 80% | +10 p.p. |

Nesta extensão ilustrativa, ocorrem 110 eventos em 300 casos, exatamente o total esperado. As diferenças se anulam no agregado. Em qual faixa o uso da previsão média mais superestimaria a demanda ao planejar a capacidade?

Para a faixa intermediária, um intervalo de Wilson de 95% para 18 eventos em 100 é de aproximadamente 11,7% a 26,7%, sob uma aproximação binomial com observações independentes e probabilidade comum do evento. A previsão média de 30% fica acima desse intervalo. Investigue a discrepância sem tratar o intervalo como um teste completo de calibração: ele não incorpora o ajuste do modelo, a escolha das faixas, probabilidades heterogêneas ou observações dependentes.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/calibration-curves.pt-BR.svg" alt="Proporções observadas e previsões médias nos dados de tumores" width="720">
</p>

*Figura 4 — Neste exemplo independente da tabela, pontos abaixo da diagonal indicam superestimação. A SVM e o procedimento selecionado coincidem. A referência Dummy aparece como um único ponto.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/pt-BR/calibration_curves.json).

Continue em [Operações de Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning).

## Materiais de estudo

- **Guia técnico** · [10_avaliacao_classificadores.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/10_avaliacao_classificadores.pdf)
- **Notebook prático** · [10_avaliacao_classificadores.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/10_avaliacao_classificadores.ipynb)

<a id="part-8"></a>

## Referências

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Cawley e Talbot (2010). On over-fitting in model selection and subsequent selection bias in performance evaluation. [JMLR](https://jmlr.csail.mit.edu/papers/v11/cawley10a.html).

[↑ Voltar ao topo](#wiki-top)
