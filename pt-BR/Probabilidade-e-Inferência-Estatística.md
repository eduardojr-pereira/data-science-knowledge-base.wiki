<a id="wiki-top"></a>

<p align="right"><em>Incerteza, estimação e evidência</em></p>

---

### Modelos probabilísticos

A probabilidade descreve incerteza sob um modelo especificado. A probabilidade condicional muda a população de referência para eventos que satisfazem o condicionamento. Independência significa que a distribuição conjunta se fatoriza; covariância zero é uma condição mais fraca, exceto sob hipóteses distribucionais especiais. Uma variável aleatória associa resultados a valores numéricos; sua esperança é uma média ponderada pela distribuição e sua variância mede a dispersão em torno dessa esperança. Uma distribuição é um modelo de variabilidade, não uma garantia de representatividade da amostra observada.

Para eventos A e B com P(A)>0 e P(B)>0, a probabilidade condicional é definida por P(A|B)=P(A∩B)/P(B). A condicional inversa é P(B|A)=P(A∩B)/P(A). Igualar essas duas fatorizações da probabilidade conjunta fornece a regra de Bayes abaixo. Ela relaciona a probabilidade a priori P(A), a probabilidade da evidência sob A e a probabilidade marginal da evidência. Se P(A)=0 e P(B)>0, então P(A|B)=0 diretamente; a condicional inversa elementar P(B|A) não está definida.

$$
P(A\mid B)=\frac{P(B\mid A)P(A)}{P(B)}
$$

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Estimação e incerteza

Um estimando é a quantidade-alvo; um estimador é uma regra aplicada aos dados amostrais; uma estimativa é o valor realizado. O viés é a diferença entre a esperança do estimador e o alvo; a variância descreve sua dispersão em amostragens repetidas. Sob observações independentes e identicamente distribuídas com variância finita σ², a média amostral tem variância σ²/n. Dependência ou probabilidades desiguais de seleção podem invalidar essa expressão simples. O teorema central do limite sustenta aproximações normais sob condições adequadas, não a afirmação de que as próprias observações têm distribuição normal.

$$
\operatorname{Var}(\bar X)=\frac{\sigma^2}{n}
$$

Um intervalo de confiança é produzido por um procedimento com cobertura especificada em amostragens repetidas, sob suas hipóteses. Um intervalo frequentista de 95% não é uma afirmação de probabilidade posterior de 95% sobre um parâmetro fixo. Um intervalo de credibilidade bayesiano tem interpretação posterior condicionada a modelo, priori e dados. Um valor-p é a probabilidade, sob o modelo nulo, de uma estatística de teste pelo menos tão extrema quanto a observada; não é a probabilidade de a hipótese nula ser verdadeira. Tamanhos de efeito, incerteza, multiplicidade e relevância prática devem acompanhar os testes.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: taxas de base

Em uma população hipotética de 10.000 pessoas, 100 têm uma condição. Um teste tem sensibilidade de 90% e especificidade de 95%. Em esperança há 90 verdadeiros positivos e 495 falsos positivos. O valor preditivo positivo é apenas 90/585≈15,38%. Trata-se de uma ilustração matemática, não de evidência sobre qualquer teste clínico. O resultado muda com a prevalência e o desempenho do teste; a transportabilidade entre populações e a amostragem devem ser justificadas.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Análise e Visualização de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/An%C3%A1lise-e-Visualiza%C3%A7%C3%A3o-de-Dados)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [Fonte](https://www.openintro.org/book/os/)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
