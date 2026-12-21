<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations">English</a></p>

*Quando substituir um modelo em produção?*

## Versione a decisão

Uma loja prevê devoluções em até 30 dias após a compra. Para cada previsão, registre o instante da decisão, as definições das variáveis, a versão do modelo e o limiar de decisão. Mantenha juntos o recorte de treino, a divisão de avaliação e as versões das transformações. Para verificar a reprodutibilidade, reconstrua uma previsão passada usando apenas os dados disponíveis naquele instante.

<a id="population-drift"></a>

## Diferencie falha na entrada de mudança na população

Suponha que os prazos de entrega ausentes passem de 2% para 12% em dois lotes de 1.000 pedidos. São 100 ausências adicionais. Compare primeiro o cálculo das variáveis no treino e em produção para os mesmos pedidos. Se uma versão do aplicativo deixou de enviar horários, corrija a entrada e reprocesse os registros afetados antes de considerar novo treino.

Uma mudança em $P(X)$ pode ocorrer com $P(Y\mid X)$ estável. Por outro lado, uma nova política de devolução pode alterar a relação condicional mesmo com entradas aparentemente familiares. Confira de imediato a qualidade das variáveis. Avalie calibração e custos dos erros apenas em grupos acompanhados por tempo suficiente para observar devoluções.

## Ensaie a reversão

Execute o candidato ao lado do modelo atual nas mesmas solicitações, sem mudar decisões. Compare previsões ausentes, latência e divergências por segmento. Defina quem pode interromper a implantação, qual versão restaurar e como verificar a recuperação. Reverter apenas os pesos pode falhar se o esquema das variáveis mudou.

A execução paralela mede o comportamento técnico. Para estimar o efeito da nova política nas devoluções, planeje uma comparação separada dos desfechos sob as duas políticas.

## Artigos relacionados

[Engenharia e Qualidade de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Engenharia-e-Qualidade-de-Dados) · [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos) · [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)

## Materiais de estudo

- **Guia técnico** · [15_pipeline_reproduzivel.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/15_pipeline_reproduzivel.pdf)
- **Notebook prático** · [15_pipeline_reproduzivel.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/15_pipeline_reproduzivel.ipynb)

## Referências

- Zinkevich, M. [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[↑ Voltar ao topo](#wiki-top)
