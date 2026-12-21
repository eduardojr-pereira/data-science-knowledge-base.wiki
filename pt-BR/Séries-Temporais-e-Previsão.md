<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Time-Series-and-Forecasting">English</a></p>

*O que se sabia no instante da previsão?*

## Reconstrua o conjunto de informações

Uma loja repõe o estoque toda segunda para as duas semanas seguintes. Defina o alvo como o total de unidades solicitadas nas duas semanas seguintes, a origem da previsão como o prazo do pedido e o horizonte como duas semanas. Em uma ruptura de estoque, vendas podem subestimar a demanda. Registre quais promoções já estavam programadas e quais foram anunciadas depois do prazo.

## Leia a série antes do ajuste

Sazonalidade é um padrão que se repete em intervalos regulares. Para investigar um ciclo semanal nos pedidos diários, compare as segundas-feiras de várias semanas.

Trace as observações em ordem temporal e compare períodos sazonais equivalentes. Uma decomposição separa tendência, padrões recorrentes e resíduo. Uma média móvel centrada utiliza observações futuras. Calculá-la na série completa antes da divisão pode gerar vazamento. Estacionariedade fraca exige média constante e covariância finita que dependa apenas da defasagem.

<a id="rolling-origin"></a>

## Simule decisões no horizonte correto

Na avaliação com origem móvel, avance a data de corte dos dados e mantenha fixo o horizonte de previsão. Aqui, cada segunda-feira inicia uma nova previsão de duas semanas.

A cada segunda-feira, na origem $t$, ajuste o modelo apenas com os dados disponíveis até o prazo do pedido. Emita as duas previsões semanais nesse instante. Compare a previsão para $t+h$ com a observação posterior. Avance um período e repita. Use o último valor conhecido ou a estação correspondente do ciclo anterior como referência.

$$
e_{t,h}=y_{t+h}-\hat y_{t+h\mid t}
$$

Para abastecer duas semanas, use as duas previsões emitidas na mesma origem. Se os erros semanais forem +8 e −3 unidades, a demanda superará a previsão em 5 unidades no total do período.

$$
E_{t,2}=\sum_{j=1}^{2}\left(y_{t+j}-\hat{y}_{t+j\mid t}\right)=e_{t,1}+e_{t,2}
$$

Em três origens simuladas, a demanda acumulada em duas semanas é 100, 120 e 90. Previsões de 95, 130 e 85 geram erros de 5, −10 e 5. A média é zero, mas o erro absoluto médio é 6,67 unidades. Uma referência com erros absolutos de 7, 8 e 9 tem média 8. Três origens ilustram o cálculo, mas oferecem pouca evidência de superioridade estável.

## Examine o que sobrou

Examine a autocorrelação dos resíduos e a cobertura dos intervalos de previsão por horizonte. Horizontes sobrepostos podem gerar erros correlacionados. Se faltar estoque custa mais do que sobrar, compare também os custos das decisões.

## Artigos relacionados

[Análise e Visualização de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/An%C3%A1lise-e-Visualiza%C3%A7%C3%A3o-de-Dados) · [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos) · [Operações de Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning)

## Materiais de estudo

- **Guia técnico** · [04_analise_de_series_temporais.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/04_analise_de_series_temporais.pdf)
- **Notebook prático** · [04_analise_de_series_temporais.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/04_analise_de_series_temporais.ipynb)

## Referências

- Hyndman, R. J.; Athanasopoulos, G. (2021). *Forecasting: Principles and Practice*. 3rd ed. OTexts. [The forecaster’s toolbox](https://otexts.com/fpp3/toolbox.html)

[↑ Voltar ao topo](#wiki-top)
