<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Model-Interpretability">English</a></p>

*A que pergunta uma explicação responde?*

## Separe três perguntas

Um modelo estima atrasos a partir da distância, da rota e do horário de saída. Podemos perguntar quais variáveis sustentam o desempenho na rede, por que uma viagem recebeu pontuação alta ou se mudar o horário ajudaria. A primeira pergunta trata do comportamento global, a segunda de uma explicação local da previsão e a terceira exige evidência sobre uma intervenção.

<a id="permutation-importance"></a>

<a id="meça-a-dependência-de-uma-variável"></a>

## Importância por permutação e dependência global do modelo

Para um modelo fixo e uma métrica em que valores maiores são melhores, calcule a pontuação em dados separados para avaliação. Embaralhe uma coluna entre observações, refaça as previsões e meça a queda. Repita o procedimento $R$ vezes. Para uma perda, inverta a subtração.

$$
I_j=s_0-\frac{1}{R}\sum_{r=1}^{R}s_{j,r}
$$

**Onde:**

- $I_j$: importância do atributo j, nas mesmas unidades do escore.
- $j$: índice do atributo.
- $s_0$: escore original.
- $s_{j,r}$: escore após permutar o atributo j na repetição r.
- $r$: índice da repetição.
- $R$: número de repetições.

Com pontuação inicial de 0,82 e resultados de 0,76, 0,78 e 0,77 após permutação, a importância é 0,05 unidade da métrica. A dispersão entre permutações mede a aleatoriedade do procedimento para aquela amostra e aquele modelo. Ela exclui a incerteza da amostragem e do treinamento.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/permutation-importance.pt-BR.svg" alt="Dez atributos ordenados pela queda na precisão média" width="720">
</p>

*Figura 1 — Permutar texture_worst provoca a maior queda média na métrica de precisão média. As hastes mostram um desvio-padrão entre as partições externas.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/breast_cancer_classification/outputs/figures/pt-BR/permutation_importance.json).

## Teste a explicação

A rota pode revelar grande parte da distância. Uma pequena queda ao permutar a distância pode refletir redundância. Por outro lado, embaralhar colunas pode criar viagens impossíveis. Compare permutações em grupo e examine casos plausíveis dentro de cada rota. Informe a métrica e a população junto com a ordenação. Na permutação conjunta, aplique a mesma permutação de linhas à distância e à rota, preservando seus pares internos. Compare a queda da métrica com as permutações individuais; relações com outras variáveis ainda podem ser rompidas.

Em uma explicação aditiva local, identifique a previsão de referência e a escala. Contribuições em logaritmo das chances não podem ser somadas diretamente a uma probabilidade. Troque o grupo de referência e verifique quais conclusões permanecem.

## Artigos relacionados

[Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina) · [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos) · [Inferência Causal e Econometria](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Infer%C3%AAncia-Causal-e-Econometria)

## Materiais de estudo

- **Guia técnico** · [17_interpretabilidade_reprodutibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/17_interpretabilidade_reprodutibilidade.pdf)
- **Notebook prático** · [17_interpretabilidade_reprodutibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/17_interpretabilidade_reprodutibilidade.ipynb)

## Referências

- scikit-learn. [Permutation feature importance](https://scikit-learn.org/stable/modules/permutation_importance.html)

[↑ Voltar ao topo](#wiki-top)
