<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Time-Series-and-Forecasting">English</a></p>

*O que se sabia no instante da previsão?*

## Reconstrua o conjunto de informações

Uma loja repõe o estoque toda segunda para as duas semanas seguintes. Defina o alvo como o total de unidades solicitadas nas duas semanas seguintes, a origem da previsão como o prazo do pedido e o horizonte como duas semanas. Em uma ruptura de estoque, vendas podem subestimar a demanda. Registre quais promoções já estavam programadas e quais foram anunciadas depois do prazo.

## Leia a série antes do ajuste

Sazonalidade é um padrão que se repete em intervalos regulares. Para investigar um ciclo semanal nos pedidos diários, compare as segundas-feiras de várias semanas.

Trace as observações em ordem temporal e compare períodos sazonais equivalentes. Uma decomposição separa tendência, padrões recorrentes e resíduo. Uma média móvel centrada utiliza observações futuras. Calculá-la na série completa antes da divisão pode gerar vazamento. Estacionariedade fraca exige média constante e covariância finita que dependa apenas da defasagem.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/plot-hourly-profile.pt-BR.svg" alt="Locações de bicicletas por hora e tipo de usuário" width="720">
</p>

*Figura 1 — Usuários cadastrados respondem por boa parte dos picos da manhã e do fim da tarde. As locações avulsas variam menos ao longo do dia.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/bike_sharing/outputs/figures/pt-BR/plot_hourly_profile.json).

<a id="rolling-origin"></a>

## Simule decisões no horizonte correto

Na avaliação com origem móvel, avance a data de corte dos dados e mantenha fixo o horizonte de previsão. Aqui, cada segunda-feira inicia uma nova previsão de duas semanas.

A cada segunda-feira, na origem $t$, ajuste o modelo apenas com os dados disponíveis até o prazo do pedido. Emita as duas previsões semanais nesse instante. Compare a previsão para $t+h$ com a observação posterior. Avance um período e repita. Use o último valor conhecido ou a estação correspondente do ciclo anterior como referência.

$$
e_{t,h}=y_{t+h}-\hat y_{t+h\mid t}
$$

**Onde:**

- $t$: origem da previsão.
- $h$: horizonte da previsão.
- $y_{t+h}$: valor observado.
- $\hat y_{t+h\mid t}$: previsão feita em t para essa data.
- $e_{t,h}$: erro de previsão, positivo quando a previsão é inferior ao observado.

Para abastecer duas semanas, use as duas previsões emitidas na mesma origem. Se os erros semanais forem +8 e −3 unidades, a demanda superará a previsão em 5 unidades no total do período.

$$
E_{t,2}=\sum_{j=1}^{2}\left(y_{t+j}-\hat{y}_{t+j\mid t}\right)=e_{t,1}+e_{t,2}
$$

**Onde:**

- $t$: origem comum da previsão.
- $j$: índice da semana após a origem.
- $y_{t+j}$: demanda observada.
- $\hat y_{t+j\mid t}$: demanda prevista.
- $E_{t,2}$: erro total em unidades de demanda.
- $e_{t,1}$: erro com sinal da primeira semana.
- $e_{t,2}$: erro com sinal da segunda semana, que pode compensar o primeiro.

Em três origens simuladas, a demanda acumulada em duas semanas é 100, 120 e 90. Previsões de 95, 130 e 85 geram erros de 5, −10 e 5. A média é zero, mas o erro absoluto médio é 6,67 unidades. Uma referência com erros absolutos de 7, 8 e 9 tem média 8. Três origens ilustram o cálculo, mas oferecem pouca evidência de superioridade estável.

No início da semana 3, suponha que a demanda até o domingo anterior esteja disponível sem atraso. A previsão emitida na semana 1 cobre as semanas 1 e 2, portanto seu alvo quinzenal está completo. A previsão emitida na semana 2 cobre as semanas 2 e 3, portanto seu alvo ainda está incompleto. Apenas a primeira origem pode fornecer um alvo quinzenal completo para o treinamento. Valores semanais já observados podem servir como atributos quando disponíveis no corte da previsão correspondente. Se houver atraso no registro, use a data efetiva de disponibilidade, e não a data do evento, para determinar a elegibilidade.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/plot-holdout.pt-BR.svg" alt="Locações diárias observadas e estimadas no período de teste" width="720">
</p>

*Figura 2 — As estimativas não acompanham uma queda brusca na demanda observada. Confira quais informações estavam disponíveis na data antes de atribuir o erro ao modelo.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/bike_sharing/outputs/figures/pt-BR/plot_holdout.json).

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
