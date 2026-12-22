<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Deep-Learning">English</a></p>

*Representações, diferenciação e dinâmica de treinamento*

## Modelos composicionais

Uma rede neural compõe transformações parametrizadas. Uma camada afim aplica uma matriz de pesos W e um viés b à representação h, seguida de ativação não linear φ. Sem não linearidades, uma composição de camadas afins continua afim. A profundidade permite representações hierárquicas e compartilhamento de parâmetros, mas não garante melhor generalização. Ativações de saída e perdas devem corresponder à tarefa: saída linear para regressão irrestrita, sigmoide para probabilidade binária e softmax para saídas categóricas mutuamente exclusivas são escolhas comuns.

$$
h_{l+1}=\phi(W_lh_l+b_l)
$$

**Onde:**

- $h_l$ é a entrada da camada $l$ e $h_{l+1}$ é sua saída.
- A camada multiplica a entrada pela matriz de pesos $W_l$, soma o vetor de vieses $b_l$ e aplica a função de ativação $\phi$.

A retropropagação aplica a regra da cadeia para calcular derivadas eficientemente pelo grafo computacional. Ela calcula gradientes; um otimizador os usa para atualizar parâmetros. Gradientes de minilotes aproximam o gradiente empírico completo, com variabilidade influenciada pela amostragem. Inicialização, escala de ativação, normalização e conexões residuais afetam a propagação do gradiente. Perda de treinamento pequena não estabelece representações úteis nem desempenho fora da distribuição de treinamento.

## Vieses indutivos arquiteturais

A convolução compartilha filtros locais entre posições espaciais; a recorrência reutiliza uma transição de estado em entradas ordenadas. A atenção calcula uma combinação ponderada de valores usando escores derivados de consultas e chaves. A atenção por produto interno escalonado divide pela raiz quadrada da dimensão da chave dₖ e aplica softmax por linha. Sem informação posicional ou outra estrutura, a autoatenção isolada não codifica ordem sequencial. Máscaras podem restringir quais posições são visíveis. Ao prever o terceiro token a partir dos dois primeiros, uma máscara causal impede o acesso ao token-alvo e aos posteriores no contexto da previsão. Caso contrário, o objetivo de treino poderia recompensar o acesso a informações indisponíveis durante a geração.

$$
\mathrm{Attention}(Q,K,V)=\mathrm{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

**Onde:**

- $Q$, $K$ e $V$ são as matrizes de consultas, chaves e valores.
- $K^T$ é a transposta da matriz de chaves.
- $d_k$ é o número de componentes de cada chave.
- A função softmax converte cada linha de escores ajustados em pesos para combinar os valores.

O aprendizado por transferência reutiliza representações aprendidas em uma tarefa ou distribuição de origem; o ajuste fino adapta parâmetros. A transferência negativa continua possível quando domínios diferem. Regularização, dropout, aumento de dados e parada antecipada alteram treinamento ou seleção do modelo; a parada antecipada exige sinal de validação distinto do teste final. Compare com referências mais simples e considere recursos computacionais e variabilidade entre treinamentos.

## Exemplo resolvido: passo de gradiente

Para uma observação escalar sintética x=2, y=1, seja a previsão wx e a perda L=(wx−y)²/2. Em w=0,25 a previsão é 0,5, a perda é 0,125 e o gradiente é (wx−y)x=−1. O otimizador usa esse gradiente e uma taxa de aprendizagem de 0,1 para atualizar o peso para w=0,35, com previsão de 0,7 e perda de 0,045. A perda diminui neste exemplo; disso não decorre afirmação sobre generalização. Para redes profundas não convexas, a mesma regra local não garante descida para passos arbitrários nem otimalidade global.

## Acompanhe o gradiente em profundidade

Em uma cadeia escalar com dez derivadas locais sucessivas de 0,5, o multiplicador do gradiente é 1/1.024. Com derivadas iguais a 2, passa a 1.024. Uma conexão residual acrescenta um caminho direto para o gradiente. Inspecione as normas por camada antes de atribuir a lentidão ao otimizador. Em uma rede com vários caminhos, as contribuições podem se reforçar ou se cancelar.

Continue em [IA Generativa e Grandes Modelos de Linguagem](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/IA-Generativa-e-Grandes-Modelos-de-Linguagem).

## Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Matem%C3%A1ticos)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Visão Computacional](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Vis%C3%A3o-Computacional)
- [Processamento de Linguagem Natural](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Processamento-de-Linguagem-Natural)

## Materiais de estudo

- **Guia técnico** · [06_backpropagation_mlp_xor.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/07_deep_learning/reference_materials/06_backpropagation_mlp_xor.pdf)
- **Notebook prático** · [06_backpropagation_mlp_xor.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/07_deep_learning/06_backpropagation_mlp_xor.ipynb)

## Referências

- Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. [mitpress.mit.edu](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [DOI](https://doi.org/10.1017/9781108679930)

[↑ Voltar ao topo](#wiki-top)
