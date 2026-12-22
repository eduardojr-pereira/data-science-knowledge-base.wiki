<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probability-and-Statistics">English</a></p>

*Incerteza, estimação e evidência*

## Modelos probabilísticos

A probabilidade descreve incerteza sob um modelo especificado. A probabilidade condicional muda a população de referência para eventos que satisfazem o condicionamento. Independência significa que a distribuição conjunta se fatoriza; covariância zero é uma condição mais fraca, exceto sob hipóteses distribucionais especiais. Uma variável aleatória associa resultados a valores numéricos; sua esperança é uma média ponderada pela distribuição e sua variância mede a dispersão em torno dessa esperança. Uma distribuição é um modelo de variabilidade, não uma garantia de representatividade da amostra observada.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/probability-distributions.pt-BR.svg" alt="Duas distribuições discretas e uma densidade normal" width="720">
</p>

*Figura 1 — Cada barra indica uma probabilidade. Na curva normal, a probabilidade corresponde à área sob a curva em um intervalo.* [Fonte](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/06_distribuicoes_de_probabilidade.ipynb).

Para eventos A e B com P(A)>0 e P(B)>0, a probabilidade condicional é definida por P(A|B)=P(A∩B)/P(B). A condicional inversa é P(B|A)=P(A∩B)/P(A). Igualar essas duas fatorizações da probabilidade conjunta fornece a regra de Bayes abaixo. Ela relaciona a probabilidade a priori P(A), a probabilidade da evidência sob A e a probabilidade marginal da evidência. Se P(A)=0 e P(B)>0, então P(A|B)=0 diretamente; a condicional inversa elementar P(B|A) não está definida.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

**Onde:**

- $A$: evento de interesse.
- $B$: evidência.
- $P(A)$: probabilidade inicial.
- $P(A\mid B)$: probabilidade atualizada.
- $P(B\mid A)$: probabilidade da evidência dado A.
- $P(B)$: probabilidade total da evidência.

## Estimação e incerteza

Um estimando é a quantidade-alvo; um estimador é uma regra aplicada aos dados amostrais; uma estimativa é o valor realizado. O viés é a diferença entre a esperança do estimador e o alvo; a variância descreve sua dispersão em amostragens repetidas. Sob observações independentes e identicamente distribuídas com variância finita σ², a média amostral tem variância σ²/n. Dependência ou probabilidades desiguais de seleção podem invalidar essa expressão simples. O teorema central do limite sustenta aproximações normais sob condições adequadas, não a afirmação de que as próprias observações têm distribuição normal.

$$
\mathrm{Var}(\bar X)=\frac{\sigma^2}{n}
$$

**Onde:**

- $\bar X$: média amostral.
- $n$: número de observações.
- $\sigma^2$: variância de uma observação.
- $\mathrm{Var}(\bar X)$: variância da média entre amostras de mesmo tamanho.

Um intervalo de confiança é produzido por um procedimento com cobertura especificada em amostragens repetidas, sob suas hipóteses. Um intervalo frequentista de 95% não é uma afirmação de probabilidade posterior de 95% sobre um parâmetro fixo. Um intervalo de credibilidade bayesiano tem interpretação posterior condicionada a modelo, priori e dados. Um valor-p é a probabilidade, sob o modelo nulo, de uma estatística de teste pelo menos tão extrema quanto a observada; não é a probabilidade de a hipótese nula ser verdadeira. Tamanhos de efeito, incerteza, multiplicidade e relevância prática devem acompanhar os testes.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/bootstrap-mean.pt-BR.svg" alt="Histograma de 2.000 médias reamostradas" width="720">
</p>

*Figura 2 — As linhas tracejadas marcam os percentis 2,5 e 97,5 das médias bootstrap calculadas a partir de 35 observações sintéticas.* [Fonte](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/07_inferencia_e_intervalos_de_confianca.ipynb).

## Exemplo resolvido: taxas de base

Em uma população hipotética de 10.000 pessoas, 100 têm uma condição. Um teste tem sensibilidade de 90% e especificidade de 95%. Em média, há 90 verdadeiros positivos e 495 falsos positivos. Entre os 585 resultados positivos esperados, 90 correspondem a pessoas com a condição. O valor preditivo positivo é apenas 90/585≈15,38%. Trata-se de uma ilustração matemática, não de evidência sobre qualquer teste clínico. O resultado muda com a prevalência e o desempenho do teste; a transportabilidade entre populações e a amostragem devem ser justificadas. Se a prevalência subir para 5%, mantendo sensibilidade e especificidade, esperam-se 450 verdadeiros positivos e 475 falsos positivos. O valor preditivo positivo passa a 450/925 ≈ 48,65%. Apenas a prevalência mudou nesta comparação hipotética.

## Atualize uma taxa incerta

Em ensaios independentes com a mesma probabilidade de sucesso, uma distribuição a priori uniforme Beta(1, 1) e três sucessos em dez ensaios produzem uma distribuição a posteriori Beta(4, 8). Sua média é 4/12, contra a proporção observada de 3/10. Repita com uma priori Beta(2, 2). A média passa a 5/14. Comunicar essa sensibilidade ajuda a distinguir a evidência das observações das hipóteses da priori.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/beta-update.pt-BR.svg" alt="Densidade Beta antes e depois de observar 18 sucessos em 30 tentativas" width="720">
</p>

*Figura 3 — Em um segundo exemplo sintético, 18 sucessos e 12 fracassos atualizam a Beta(2, 2) para Beta(20, 14). A distribuição a posteriori se concentra perto de 0,6.* [Fonte](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/b8f591c3a27d21dcee2bdb953b605e2719f48c2f/03_statistics/09_inferencia_bayesiana.ipynb).

Continue em [Inferência Causal e Econometria](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Infer%C3%AAncia-Causal-e-Econometria).

## Artigos relacionados

- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Análise e Visualização de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/An%C3%A1lise-e-Visualiza%C3%A7%C3%A3o-de-Dados)

## Materiais de estudo

- **Guia técnico** · [07_inferencia_e_intervalos_de_confianca.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/07_inferencia_e_intervalos_de_confianca.pdf)
- **Notebook prático** · [07_inferencia_e_intervalos_de_confianca.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/07_inferencia_e_intervalos_de_confianca.ipynb)

## Referências

- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [openintro.org](https://www.openintro.org/book/os/)

[↑ Voltar ao topo](#wiki-top)
