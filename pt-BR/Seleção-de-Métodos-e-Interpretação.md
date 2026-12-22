<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Method-Selection">English</a></p>

*Objetivos, pressupostos e decisões científicas*

## Da pergunta ao modelo

Um método se justifica pelo alvo, estrutura dos dados, hipóteses e custo dos erros. Uma pergunta descritiva pode exigir apenas uma distribuição ou um contraste entre grupos. Uma pergunta preditiva exige previsão ou regra de decisão avaliada em observações inéditas representativas. Uma pergunta causal exige estratégia de identificação antes da estimação. A mesma equação de regressão pode servir às três, mas interpretação e condições de validade diferem.

| Problema | Abordagem candidata | Verificação crítica |
|---|---|---|
| Predição contínua | Regressão linear ou não linear | Escala, resíduos, generalização |
| Desfecho binário | Modelo logístico ou classificador | Calibração, prevalência, custos decisórios |
| Desfecho dependente do tempo | Modelo temporal ou de espaço de estados | Origem da previsão, sazonalidade, vazamento temporal |
| Estrutura sem rótulos | Agrupamento ou redução dimensional | Representação, distância, estabilidade |
| Efeito de intervenção | Desenho randomizado ou observacional justificado | Hipóteses de identificação |

Comece com uma referência simples e aumente a complexidade apenas quando ela resolver uma limitação diagnosticada. Capacidade do modelo, interpretabilidade e latência são objetivos concorrentes; nenhum método domina sob todo processo gerador de dados.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/knn-validation.pt-BR.svg" alt="F1 macro de treino e validação por número de vizinhos no Iris" width="720">
</p>

*Figura 1 — Com um vizinho, o F1 de treino chega a 1 e o de validação fica abaixo disso. As hastes indicam o desvio-padrão entre as partições de validação.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/pt-BR/knn_validation.json).

## Interpretação e raciocínio diagnóstico

Na interpretação de modelos, identifique primeiro a grandeza analisada. Uma variação unitária no logaritmo das chances tem outro significado na escala de probabilidade.

Um coeficiente descreve uma relação dependente do modelo sob sua parametrização. Em regressão linear aditiva, uma inclinação descreve uma diferença ajustada mantendo os demais preditores fixos; isso pode não descrever uma intervenção experimentalmente viável. Preditores correlacionados podem desestabilizar estimativas de coeficientes. Gráficos de resíduos podem revelar heterocedasticidade, padrões não lineares ou dependência; não encontrar padrão não prova que as hipóteses valem.

A interpretação global resume o comportamento do modelo em uma população; a local explica uma previsão específica em relação a uma referência definida. A importância por permutação mede uma mudança de desempenho sob perturbação de uma entrada, não importância intrínseca ou causal. Atributos correlacionados podem compartilhar ou distorcer essa importância. A dependência parcial pode calcular a média das previsões em regiões com pouco suporte nos dados. Explique a distribuição de referência e avalie a estabilidade entre amostras válidas.

Em uma regressão ajustada, o resíduo bruto é a resposta observada menos seu valor ajustado, eᵢ=yᵢ−ŷᵢ. Um resíduo não é o erro populacional não observado; outras definições de resíduo são úteis em modelos não gaussianos. Resíduos de treinamento não estimam, por si sós, o erro em novas observações.

## Exemplo resolvido: custos decisórios

A perda decisória atribui um custo a cada combinação de ação e resultado. Pondere os custos pelas respectivas probabilidades para comparar as ações.

Suponha que um falso positivo custe 2 unidades, um falso negativo custe 8 unidades e decisões corretas tenham custo zero. Seja p=P(Y=1|X=x) a probabilidade condicional verdadeira do evento, dada toda a informação decisória X=x. Com custos constantes, agir tem perda esperada condicional 2(1−p), enquanto não agir tem perda 8p. Agir é ótimo no sentido de Bayes quando p>0,2, na ausência de outras restrições. Em p=0,2, ambas as ações têm perda esperada de 1,6 unidade.

Se p for um escore calibrado de modo que P(Y=1|p)=p, o limiar minimiza a perda esperada entre regras que usam apenas esse escore; a calibração agregada não garante otimalidade entre regras que usam todo X. Probabilidades estimadas, custos heterogêneos e restrições de capacidade podem alterar a política ótima. Avalie a política decisória independentemente.

$$
2(1-p)<8p\iff p>0.2
$$

**Onde:**

- $p$: probabilidade do evento.
- $2(1-p)$: custo esperado de agir.
- $8p$: custo esperado de não agir.
- $0.2$: limiar de probabilidade em que os custos são iguais.

Suponha agora que haja apenas uma intervenção disponível e três casos com probabilidades de 0,25, 0,40 e 0,70. Com os mesmos custos e recursos iguais por intervenção, a economia esperada de agir em vez de não agir é 10p − 2: respectivamente 0,5, 2 e 5 unidades. As três ações têm economia esperada positiva, mas a terceira maximiza a economia sob a restrição de capacidade. Custos ou recursos diferentes podem alterar essa ordenação.

## Escolha a unidade de avaliação

Para estimar demanda por loja, escolha a divisão antes do algoritmo. Para prever o próximo mês nas lojas existentes, reserve meses futuros. Para prever uma loja nova, separe lojas inteiras. Para inaugurações no ano seguinte, combine as duas restrições. Um modelo pode passar no primeiro teste memorizando efeitos das lojas e falhar nos outros dois.

Continue em [Interpretabilidade de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Interpretabilidade-de-Modelos).

## Artigos relacionados

- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)

## Materiais de estudo

- **Guia técnico** · [01_fundamentos_ml.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/01_fundamentos_ml.pdf)
- **Notebook prático** · [01_fundamentos_ml.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/01_fundamentos_ml.ipynb)

## Referências

- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [otexts.com](https://otexts.com/fpp3/)

[↑ Voltar ao topo](#wiki-top)
