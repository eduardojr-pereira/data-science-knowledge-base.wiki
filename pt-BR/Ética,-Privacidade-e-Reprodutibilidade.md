<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility">English</a></p>

*Responsabilidade, governança e evidência confiável*

## Equidade e responsabilidade

Compromissos de calibração surgem quando se exige que um mesmo escore tenha o mesmo significado entre grupos e que a regra de decisão também iguale as taxas de erro. Avalie cada exigência separadamente. Se o mesmo escore indicar o mesmo risco nos dois grupos, as taxas de erro também serão iguais?

Dados e rótulos são produtos de mensuração e processos institucionais. Seleção, decisões históricas, cobertura incompleta, variáveis proxy e erro de rotulação podem gerar consequências desiguais. Equidade não é um escalar universal: paridade demográfica compara taxas de decisão positiva, igualdade de oportunidade compara taxas de verdadeiros positivos e equalized odds compara taxas de verdadeiros e falsos positivos entre grupos. Calibração trata da relação entre probabilidades previstas e frequências observadas. Esses critérios podem conflitar, particularmente sob taxas de base diferentes e predição imperfeita. O critério escolhido deve ser justificado no contexto decisório, com populações afetadas e incerteza explicitamente consideradas.

Um modelo é apenas parte de um sistema de decisão. Documente usos pretendidos e excluídos, custos de erro, mecanismos de recurso, supervisão humana e consequências de retroalimentação. Uma previsão estatisticamente acurada pode sustentar intervenção nociva ou injustificada. Remover uma coluna sensível não impede outras entradas de atuar como proxies.

Por exemplo, em uma auditoria sintética, o grupo A tem 80 verdadeiros positivos entre 100 positivos reais e o grupo B tem 30 entre 50. As taxas de verdadeiros positivos são 0,8 e 0,6, diferença de 0,2. Isso isoladamente não determina equidade: incerteza, taxas de falsos positivos, seleção dos grupos, qualidade dos rótulos e consequências posteriores devem ser examinadas. Disparidade documentada é evidência para investigação, não prova automática de causa específica. Portanto, ambos os grupos têm 20 falsos negativos, mas suas taxas de falsos negativos são 20% e 40%. Pergunte quem suporta as consequências dos positivos não identificados e como a regra decisória os afeta.

Suponha agora que A tenha 10 falsos positivos entre 200 negativos reais e B tenha 8 entre 80. As taxas de falsos positivos são 5% e 10%. Qual grupo enfrenta mais alarmes falsos por 100 negativos? Explique por que comparar apenas as contagens inverte a conclusão.

## Privacidade e governança

Minimização de dados, limitação de finalidade, controles de acesso, políticas de retenção e proveniência tratam aspectos distintos do uso responsável. A pseudonimização substitui identificadores diretos, mas não impede por si só reidentificação por informação auxiliar. Garantias de privacidade exigem adversário ou modelo matemático definido. Sob privacidade diferencial ε, a probabilidade de qualquer evento de saída S de um mecanismo aleatorizado M em bases vizinhas D e D' satisfaz a desigualdade abaixo; a definição de vizinhança importa. Um ε menor impõe limite mais forte nessa forma pura, com possíveis custos de utilidade. A composição de divulgações exige contabilização de privacidade.

$$
P[M(D)\in S]\le e^\varepsilon P[M(D')\in S]
$$

**Onde:**

- $D$: primeira base de dados.
- $D'$: base de dados vizinha.
- $M$: mecanismo aleatório.
- $S$: conjunto de saídas possíveis.
- $P$: probabilidade sobre a aleatoriedade de M.
- $\varepsilon$: parâmetro de privacidade.
- $e^\varepsilon$: limite multiplicativo.

Governança ética é mais ampla que conformidade legal. Leis e licenças aplicáveis devem ser verificadas segundo jurisdição, uso e data; não decorre autorização legal universal da disponibilidade de dados.

## Reprodutibilidade e evidência independente

Uma análise reprodutível registra identidades e restrições de acesso aos dados, transformações, ambiente, código, aleatorização, desenho avaliativo, resultados e limitações. Um checksum estabelece identidade de bytes, não validade científica. Uma semente fixa pode ajudar a reexecutar, mas não garante resultados idênticos em todas as plataformas numéricas. Diferencie repetição da execução de uma análise de replicação independente de uma descoberta científica com novas evidências. Quando dados não puderem ser compartilhados, documente a razão e ofereça via autorizada de validação em vez de alegar reprodutibilidade irrestrita.

## Permita a conferência independente

Para dados restritos, disponibilize o esquema, um exemplo sintético e a regra exata de agregação quando permitido. Registre as exclusões em cada etapa e explique como um revisor autorizado poderia reproduzir a estimativa. Um hash coincidente comprova a identidade dos bytes, mas não comprova consentimento, representatividade ou validade.

Continue em [Operações de Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning).

## Artigos relacionados

- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Aplicações Práticas](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aplica%C3%A7%C3%B5es-Pr%C3%A1ticas)

## Materiais de estudo

- **Guia técnico** · [17_interpretabilidade_reprodutibilidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/17_interpretabilidade_reprodutibilidade.pdf)
- **Notebook prático** · [17_interpretabilidade_reprodutibilidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/17_interpretabilidade_reprodutibilidade.ipynb) — use-o para verificar se uma interpretação pode ser reproduzida.

## Referências

- Barocas, S.; Hardt, M.; Narayanan, A. (2023). *Fairness and Machine Learning: Limitations and Opportunities*. MIT Press. [fairmlbook.org](https://fairmlbook.org/)
- Dwork, C.; Roth, A. (2014). *The Algorithmic Foundations of Differential Privacy*. [DOI](https://doi.org/10.1561/0400000042)
- The Turing Way Community. *The Turing Way: A handbook for reproducible, ethical and collaborative research*. Versão 1.2.3 (2025), versão arquivada: [DOI](https://doi.org/10.5281/zenodo.15213042). [Guia online](https://book.the-turing-way.org/reproducible-research/reproducible-research/) (acesso em 9 de dezembro de 2026).

[↑ Voltar ao topo](#wiki-top)
