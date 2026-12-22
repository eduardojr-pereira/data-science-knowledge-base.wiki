<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Causal-Inference-and-Econometrics">English</a></p>

*O que teria acontecido sem o programa?*

## Defina a comparação

Uma cidade subsidia cursos de qualificação. O desfecho é a renda mensal seis meses depois, incluindo renda zero para quem não trabalha. Restringir a amostra a quem está empregado após o curso muda a população e pode introduzir viés de seleção se o curso afetar o emprego.

Seja $D$ o indicador de participação. O efeito médio sobre os participantes compara a renda com o curso à renda que essas mesmas pessoas teriam recebido sem ele.

$$
\mathrm{ATT}=E[Y(1)-Y(0)\mid D=1]
$$

**Onde:**

- $Y(1)$ e $Y(0)$ são os rendimentos potenciais com e sem capacitação.
- $D=1$ seleciona os participantes.
- A esperança condicional $E$ representa a média das diferenças individuais nesse grupo, o efeito médio do tratamento sobre os tratados (ATT).

Observamos apenas um resultado por pessoa. A motivação pode afetar tanto a matrícula quanto a renda. Sua omissão pode correlacionar a participação com o erro da regressão, uma fonte de endogeneidade. Desenhe essas duas setas antes de escolher os controles. Ajustar pela colocação profissional posterior pode eliminar parte do efeito de interesse.

## Uma comparação no tempo

Neste exemplo, o método de diferenças em diferenças pressupõe tendências paralelas. Sem o curso, os dois grupos teriam a mesma variação média de renda. Os níveis iniciais podem diferir.

Em um painel fictício, a renda média dos mesmos participantes passa de 1.800 para 2.100 unidades monetárias. No grupo de comparação, passa de 2.000 para 2.150. A renda do grupo de comparação aumentou 150. Sob tendências paralelas na ausência do curso, somar esse acréscimo aos 1.800 iniciais dos participantes resulta em uma média contrafactual de 1.950.

| Grupo | Antes | Depois |
|---|---:|---:|
| Participantes | 1.800 | 2.100 |
| Comparação | 2.000 | 2.150 |

$$
\widehat{\mathrm{DiD}}=(2100-1800)-(2150-2000)=150
$$

**Onde:**

- $\widehat{\mathrm{DiD}}$ é a estimativa de diferenças em diferenças.
- O primeiro par de parênteses mostra a variação do rendimento mensal dos participantes (+300) e o segundo, a do grupo de comparação (+150).

A estimativa é 150 por mês. A abertura de uma fábrica apenas na cidade tratada no mesmo período poderia explicar toda a diferença. Examine tendências anteriores, antecipação, efeitos sobre o grupo de comparação e perdas de acompanhamento. Tendências anteriores semelhantes não comprovam a trajetória futura ausente.

Suponha que os participantes teriam recebido um acréscimo adicional de 50 mesmo sem o curso, devido a um choque local que afeta seu grupo. A média contrafactual passa a 2.000 e o contraste ajustado é 100. Com um acréscimo adicional de 150, o contraste chega a zero. São cenários de sensibilidade, não estimativas do choque obtidas da tabela observada. Sob tendências paralelas sem tratamento e as demais hipóteses de identificação, o contraste original estima o efeito médio do tratamento entre os participantes.

## Quando o desenho muda

Variáveis instrumentais exploram uma fonte externa de variação na participação para identificar um efeito causal sob hipóteses adicionais.

Efeitos fixos individuais absorvem diferenças estáveis. Efeitos de tempo absorvem choques comuns. A fábrica continua sendo um problema. Se os convites fossem sorteados, estime primeiro o efeito do convite. Usá-lo como instrumento para a frequência exige também relevância, exclusão e, para um efeito local entre quem adere por causa do convite, monotonicidade. Uma indicação de emprego junto com o convite ameaça a exclusão.

## Artigos relacionados

[Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa) · [Probabilidade e Inferência Estatística](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica) · [Interpretabilidade de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Interpretabilidade-de-Modelos)

## Materiais de estudo

- **Guia técnico** · [04_amostragem_e_experimentos.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/04_amostragem_e_experimentos.pdf)
- **Notebook prático** · [04_amostragem_e_experimentos.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/04_amostragem_e_experimentos.ipynb) (pré-requisito de desenho de pesquisa; não reproduz o exemplo de diferenças em diferenças)

## Referências

- Cunningham, S. *Causal Inference: The Remix*. [Difference-in-Differences](https://mixtape.scunning.com/09-difference_in_differences) · [Instrumental Variables](https://mixtape.scunning.com/07-instrumental_variables)

[↑ Voltar ao topo](#wiki-top)
