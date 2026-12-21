<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Generative-AI-and-Large-Language-Models">English</a></p>

*De onde vem a evidência para uma resposta?*

## Dos tokens às respostas

Um modelo de linguagem autorregressivo atribui probabilidades ao próximo token a partir do contexto e dos tokens anteriores. Um token pode representar parte de uma palavra. A probabilidade de uma sequência segue a regra da cadeia. Aqui $c$ inclui a pergunta e os materiais recuperados.

$$
P(x_{1:T}\mid c)=\prod_{t=1}^{T}P(x_t\mid x_{<t},c)
$$

A atenção combina informações entre posições. A decodificação determina como escolher o próximo token. Uma continuação provável pode trazer um valor desatualizado. Reduzir a variabilidade da amostragem pode fazer o mesmo erro se repetir de forma consistente.

## Localize uma falha de recuperação

Imagine dois guias fictícios de um curso. A edição de 2024 exige 20 horas e a de 2025 exige 24. A pergunta é sobre 2025. Divida os guias em trechos que mantenham edição, seção e fonte. Recupere candidatos, confira as datas e forneça os trechos selecionados ao gerador.

Se apenas 2024 foi recuperado, investigue indexação e filtros. Se ambas as edições chegaram ao modelo e a resposta indica 20 horas, examine a seleção da evidência pelo gerador. Se não houver trecho pertinente, explicite a lacuna. Uma citação ao documento correto é insuficiente quando o trecho contradiz a resposta.

## Avalie cada etapa

Em um teste fictício com 20 perguntas respondíveis, a busca encontra evidência para 16. Dessas respostas, 12 estão corretas e fundamentadas. A taxa de recuperação é 80%, o acerto condicional é 75% e o acerto fundamentado de ponta a ponta é 60%. Teste separadamente perguntas sem resposta e conte afirmações sem apoio. Fixe a versão do acervo, a profundidade da busca e a rubrica de avaliação ao comparar sistemas.

## Artigos relacionados

[Processamento de Linguagem Natural](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Processamento-de-Linguagem-Natural) · [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo) · [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade)

## Materiais de estudo

- **Guia técnico** · [15_rag.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/reference_materials/15_rag.pdf)
- **Notebook prático** · [15_rag.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/15_rag.ipynb)

## Referências

- Lewis et al. (2020). [Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks](https://arxiv.org/abs/2005.11401)
- Vaswani et al. (2017). [Attention Is All You Need](https://arxiv.org/abs/1706.03762)

[↑ Voltar ao topo](#wiki-top)
