<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations">English</a></p>

*Álgebra linear, cálculo e otimização*

## Representação e geometria

Um vetor representa uma sequência ordenada de atributos numéricos; uma matriz representa uma transformação linear ou uma organização de observações. Em uma matriz de observações X com n linhas e p colunas, as linhas representam unidades observacionais e as colunas representam variáveis. Essa representação não torna todas as colunas comensuráveis: mudar uma unidade de medida pode alterar distâncias euclidianas, produtos internos e a importância relativa de uma variável em uma penalidade. A centralização remove a média amostral; dividir por um desvio padrão positivo produz valores adimensionais, mas é indefinido para variáveis constantes. Nenhuma dessas operações elimina confundimento.

Para relacionar vetor e matriz, tome duas colunas de uma matriz como vetores. Verifique a ortogonalidade calculando o produto interno.

O produto interno conecta geometria e predição. Vetores ortogonais têm produto interno zero; colunas linearmente independentes fornecem coordenadas únicas em seu espaço gerado. O posto de uma matriz é a dimensão do espaço gerado por suas colunas ou, equivalentemente, por suas linhas. As colunas são linearmente independentes se a única combinação linear que resulta no vetor zero tem todos os coeficientes iguais a zero.

Se posto(X)<p, existe um vetor não nulo v tal que Xv=0; logo, β e β+v produzem valores ajustados idênticos. Assim, uma matriz de desenho de posto deficiente não identifica unicamente todos os coeficientes de mínimos quadrados sem penalização; contudo, o vetor ajustado é a projeção ortogonal única sobre o espaço das colunas. Por exemplo, se a segunda coluna é o dobro da primeira, apenas β₁+2β₂ é identificado pelos valores ajustados. Posto completo de colunas garante solução única de mínimos quadrados, mas não identificação causal ou bom condicionamento numérico.

A decomposição em valores singulares (SVD) separa uma matriz em direções ortogonais e valores singulares não negativos. Para dados centralizados, a análise de componentes principais (PCA) usa os vetores singulares à direita para definir direções de variância amostral máxima. Variância elevada não equivale a relevância preditiva ou explicação científica.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/pca-explained-variance.pt-BR.svg" alt="Variância por componente principal no Iris" width="720">
</p>

*Figura 1 — Os dois primeiros eixos capturam cerca de 96% da variância. Essa proporção, por si só, diz pouco sobre a separação das classes.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/iris_species_classification/outputs/figures/pt-BR/pca_explained_variance.json).

## Derivadas e otimização

Uma derivada mede sensibilidade local; um gradiente reúne derivadas parciais de uma função escalar. Minimizar uma perda diferenciável L em parâmetros θ sem restrições fornece a condição necessária de estacionariedade ∇L(θ)=0 em um mínimo local interior, não uma condição suficiente em geral. O gradiente descendente atualiza os parâmetros com passo positivo η. Para perdas convexas diferenciáveis, um ponto estacionário é minimizador global; a convexidade estrita garante no máximo um minimizador. Perdas não convexas podem admitir pontos de sela, mínimos locais e direções planas. O condicionamento determina a sensibilidade a perturbações; um problema teoricamente solucionável pode ser numericamente instável.

$$
\theta_{t+1}=\theta_t-\eta\nabla L(\theta_t)
$$

**Onde:**

- $t$: índice da iteração.
- $\theta_t$: vetor de parâmetros atual.
- $\theta_{t+1}$: vetor de parâmetros atualizado.
- $\eta$: taxa de aprendizagem.
- $L$: função de perda.
- $\nabla L(\theta_t)$: gradiente da perda nos parâmetros atuais.

Em um domínio convexo, uma função convexa satisfaz L((1−t)a+tb) ≤ (1−t)L(a)+tL(b) para 0≤t≤1. Seu gráfico fica sobre ou abaixo da corda entre dois pontos. A convexidade estrita torna a desigualdade estrita para pontos distintos e t estritamente entre zero e um; por si só, não garante a existência de um minimizador.

## Exemplo resolvido: mínimos quadrados

Para as observações (x,y)=(1,2),(2,3),(3,4), ajuste uma reta sem intercepto como ilustração. A derivada da perda quadrática é 2 Σ xᵢ(xᵢβ−yᵢ); sua segunda derivada é 2 Σ xᵢ²=28, positiva. Igualar a derivada a zero fornece a solução única abaixo. A reta ajustada difere da relação afim verdadeira y=x+1 porque a classe de hipóteses escolhida exclui o intercepto. A otimização numérica não corrige um modelo mal especificado.

$$
\hat\beta=\frac{\sum_i x_i y_i}{\sum_i x_i^2}=\frac{20}{14}=\frac{10}{7}
$$

**Onde:**

- $\hat\beta$: inclinação estimada da reta que passa pela origem.
- $i$: índice da observação.
- $x_i$: preditor da observação i.
- $y_i$: resposta da observação i.
- $\sum_i$: soma sobre as três observações.

## Quando duas colunas contam a mesma história

Uma regressão inclui uma distância em metros e a mesma distância em quilômetros. A segunda coluna é a primeira dividida por 1.000. Aumentar em uma unidade o coeficiente dos metros e reduzir em 1.000 o dos quilômetros mantém todas as previsões. Os valores ajustados podem ser únicos mesmo quando os coeficientes são indeterminados. Retire a representação redundante. Para colunas quase dependentes, examine os valores singulares e use QR ou SVD em vez de inverter explicitamente a matriz das equações normais. Para uma distância de 1.000 m (1 km), os pares de coeficientes (1, 0) e (0, 1.000) contribuem ambos com 1.000 para a previsão. Qual coeficiente individual pode ser identificado apenas com essas colunas redundantes? Nenhum.

Continue em [Interpretabilidade de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Interpretabilidade-de-Modelos).

## Artigos relacionados

- [Probabilidade e Inferência Estatística](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica)
- [Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina)
- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo)

## Materiais de estudo

- **Guia técnico** · [12_regressao_linear.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/reference_materials/12_regressao_linear.pdf)
- **Notebook prático** · [12_regressao_linear.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/05_machine_learning/12_regressao_linear.ipynb)

## Referências

- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Voltar ao topo](#wiki-top)
