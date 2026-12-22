<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization">English</a></p>

*Mensuração, preparação e raciocínio exploratório*

## Ciclo de vida e mensuração

As escalas de mensuração determinam como interpretar um zero. Em uma contagem de vendas, diferencie uma loja sem vendas da ausência de dados sobre a loja.

O ciclo de vida conecta pergunta, aquisição, validação, transformação, análise, comunicação e revisão posterior. Cada observação deve ter unidade, referência temporal, significado e proveniência definidos. Um tipo de dado descreve a representação, enquanto uma escala de mensuração define operações significativas: categorias nominais permitem igualdade, ordinais permitem ordem, escalas intervalares permitem diferenças e escalas de razão permitem razões significativas. Um identificador armazenado como inteiro não é automaticamente uma medida quantitativa.

Verifique chaves, unidades, domínios, duplicatas, ordem temporal e ausência de valores antes da modelagem. Registros repetidos podem ser medidas repetidas válidas, não erros. Seja Y o conjunto de dados completos e R o padrão de observação (1 para observado, 0 para ausente). Para cada padrão possível r, Y_obs(r) denota os componentes observados correspondentes e Y_mis(r) os ausentes. MCAR exige que a probabilidade de cada padrão seja independente dos dados completos Y. MAR admite dependência de Y_obs(r), mas não de Y_mis(r) quando Y_obs(r) é fixado, para cada padrão r. MNAR significa que essa condição MAR não é satisfeita. A fatorização correspondente a MAR é

$$
P(R=r\mid Y=y)=P(R=r\mid Y_{\mathrm{obs}(r)}=y_{\mathrm{obs}(r)})
$$

**Onde:**

- $R=r$: padrão de entradas observadas.
- $Y=y$: todos os valores, inclusive os ausentes.
- $\mathrm{obs}(r)$: índices observados sob o padrão r.
- $P$: operador de probabilidade.
- $\mid$: condicionamento à expressão à direita.

Em uma pesquisa, a perda de formulários independente de todos os dados poderia aproximar MCAR. A não resposta dependente apenas da idade registrada poderia satisfazer MAR se a idade explicasse toda a dependência da resposta. A omissão da renda que ainda depende do valor não informado, mesmo após condicionar à informação observada, seria MNAR. São mecanismos hipotéticos, não classificações inferidas da amostra observada. Em geral, não é possível distinguir MAR de MNAR apenas com os dados observados. Use conhecimento substantivo e análise de sensibilidade. Ajuste transformações aprendidas somente na partição de treinamento pertinente em trabalhos preditivos; a validade da imputação para inferência também depende das hipóteses sobre ausência e do modelo de análise. Suponha que oito de dez respostas previstas tenham média 100. Se os dois valores ausentes tiverem média 60 ou 140, a média completa seria 92 ou 108, respectivamente. Esses cenários quantificam a sensibilidade; não identificam o mecanismo de ausência.

## Análise exploratória e codificação visual

A EDA examina distribuições, observações incomuns, relações, subgrupos e estrutura temporal. Histogramas dependem da definição das classes; box plots resumem características distribucionais, mas podem ocultar multimodalidade; diagramas de dispersão mostram estrutura conjunta, mas a sobreposição pode ocultar densidade. Uma linha conecta observações ordenadas e não deve insinuar continuidade significativa entre categorias sem ordem. Compare denominadores e escalas equivalentes, mostre unidades e tamanhos amostrais, use posição ou comprimento para comparações quantitativas precisas e cor como codificação complementar. A cor não deve ser o único meio de transmitir distinções essenciais. Incerteza e dados ausentes pertencem à explicação visual quando pertinentes.

A correlação resume associação sob sua definição. A correlação de Pearson mede associação linear, pode ser distorcida por valores extremos e é indefinida para variáveis constantes. A correlação por postos capta associação monotônica. Nenhuma estabelece causalidade. Examine relações estratificadas e resíduos em vez de interpretar um coeficiente isoladamente.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/petal-scatter.pt-BR.svg" alt="Largura e comprimento das pétalas por espécie de íris" width="720">
</p>

*Figura 1 — Setosa forma um grupo distinto. Versicolor e virginica se sobrepõem nessas duas medidas.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/pt-BR/petal_scatter.json).

## Estrutura temporal e previsão

Séries temporais possuem índice ordenado; observações podem depender entre defasagens. Um processo fracamente estacionário tem média e variância constantes e autocovariância dependente apenas da defasagem. Tendências, padrões sazonais e rupturas estruturais podem violar estacionariedade. A decomposição separa componentes sob representação aditiva ou multiplicativa escolhida, não mecanismo físico identificado unicamente. A autocorrelação mede associação entre defasagens; suavização e diferenciação alteram o sinal e podem perder informação. Defina horizonte e informação disponível em cada origem de previsão. Compare com referências ingênuas ou sazonais e avalie sequencialmente; divisão aleatória por linhas pode vazar informação futura. Relate incerteza preditiva e diferencie observação inesperada de evidência de ruptura estrutural.

## Exemplo resolvido: escolha do denominador

Um serviço hipotético registra 20 falhas em 100 operações no período A e 30 em 300 no período B. As contagens aumentam 50%, mas as taxas de falha caem de 20% para 10%. A taxa geral correta é 50/400=12,5%, não a média não ponderada das taxas dos períodos (15%). O gráfico apropriado depende da pergunta: contagens para carga de trabalho, taxas para risco por operação. Nenhuma comparação estabelece a causa da mudança; diferenças na composição das operações ou no registro podem explicá-la.

## Escolha a comparação visual

A filial A recebeu 12 reclamações em 100 pedidos e a B recebeu 30 em 1.000. Qual precisa de mais atendentes se cada reclamação exige o mesmo tempo? Represente as contagens em barras com origem em zero. Depois, use pontos para mostrar reclamações por 100 pedidos e indique o tamanho de cada amostra. A demanda de atendimento é maior em B, enquanto A registra 12 reclamações por 100 pedidos contra 3 em B. Explique a inversão da ordem.

Continue em [Séries Temporais e Previsão](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/S%C3%A9ries-Temporais-e-Previs%C3%A3o).

## Artigos relacionados

- [Bancos de Dados Relacionais e NoSQL](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Bancos-de-Dados-Relacionais-e-NoSQL)
- [Probabilidade e Inferência Estatística](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)

## Materiais de estudo

- **Guia técnico** · [01_analise_exploratoria_de_dados.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/01_analise_exploratoria_de_dados.pdf)
- **Notebook prático** · [01_analise_exploratoria_de_dados.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/01_analise_exploratoria_de_dados.ipynb)

## Referências

- Munzner, T. (2014). *Visualization Analysis and Design*. CRC Press. [cs.ubc.ca](https://www.cs.ubc.ca/~tmm/vadbook/)
- Little, R. J. A.; Rubin, D. B. (2019). *Statistical Analysis with Missing Data*. 3rd ed. Wiley. [DOI](https://doi.org/10.1002/9781119482260)
- NIST/SEMATECH. *Engineering Statistics Handbook*. [nist.gov](https://www.nist.gov/programs-projects/nistsematech-engineering-statistics-handbook)
- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [otexts.com](https://otexts.com/fpp3/)

[↑ Voltar ao topo](#wiki-top)
