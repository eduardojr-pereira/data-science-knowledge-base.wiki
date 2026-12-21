<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations">English</a></p>

*Quando substituir um modelo em produção?*

## Versione a decisão

Uma loja prevê devoluções em até 30 dias após a compra. Para cada previsão, registre o instante da decisão, as definições das variáveis, a versão do modelo e o limiar de decisão. Mantenha juntos o recorte de treino, a divisão de avaliação e as versões das transformações. Para verificar a reprodutibilidade, reconstrua uma previsão passada usando apenas os dados disponíveis naquele instante.

<a id="population-drift"></a>

## Diferencie falha na entrada de mudança na população

Em dois lotes de 1.000 pedidos cada, a quantidade de pedidos sem prazo de entrega registrado passa de 20 para 120, ou de 2% para 12%. São 100 ausências adicionais. O que mudou na coleta? Compare primeiro o cálculo das variáveis no treino e em produção para os mesmos pedidos. Se uma versão do aplicativo deixou de enviar horários, corrija a entrada e reprocesse os registros afetados antes de considerar novo treino.

Aqui, $X$ representa os atributos do pedido e $Y$ indica se houve devolução em até 30 dias. O drift nas entradas, uma mudança em $P(X)$, pode ocorrer com $P(Y\mid X)$ estável. Por outro lado, uma nova política de devolução pode alterar a relação condicional mesmo com entradas aparentemente familiares. Confira de imediato a qualidade das variáveis. Avalie calibração e custos dos erros apenas em grupos acompanhados por tempo suficiente para observar devoluções. Para um alvo definido como devolução em até 30 dias, um pedido acompanhado por apenas dez dias sem devolução ainda não é um negativo confirmado. Esse desfecho ainda não maturado difere de um horário de entrada ausente.

<a id="shadow-deployment"></a>

## Teste o candidato em paralelo

Na **execução paralela** (*shadow deployment*), o candidato processa as mesmas solicitações que o modelo em produção. Somente o modelo em produção orienta as decisões. Compare previsões ausentes, latência e divergências por segmento.

## Ensaie a reversão

Designe um responsável para restaurar o modelo anterior, as transformações e o esquema de entrada em ambiente de teste. Reprocesse um conjunto fixo de solicitações. Confira se cada previsão esperada chega no prazo acordado e reproduz o valor arquivado dentro da tolerância definida previamente. A execução paralela por si só não estabelece o efeito de uma nova política de devolução.

## Artigos relacionados

[Engenharia e Qualidade de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Engenharia-e-Qualidade-de-Dados) · [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos) · [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)

## Materiais de estudo

- **Guia técnico** · [15_pipeline_reproduzivel.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/15_pipeline_reproduzivel.pdf)
- **Notebook prático** · [15_pipeline_reproduzivel.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/15_pipeline_reproduzivel.ipynb)

## Referências

- Zinkevich, M. [Rules of Machine Learning](https://developers.google.com/machine-learning/guides/rules-of-ml)

[↑ Voltar ao topo](#wiki-top)
