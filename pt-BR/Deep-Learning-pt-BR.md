<a id="wiki-top"></a>

<div align="center">

# Aprendizado Profundo

*Representações, diferenciação e dinâmica de treinamento*

</div>

---

### Modelos composicionais

Uma rede neural compõe transformações parametrizadas. Uma camada afim aplica uma matriz de pesos W e um viés b à representação h, seguida de ativação não linear φ. Sem não linearidades, uma composição de camadas afins continua afim. A profundidade permite representações hierárquicas e compartilhamento de parâmetros, mas não garante melhor generalização. Ativações de saída e perdas devem corresponder à tarefa: saída linear para regressão irrestrita, sigmoide para probabilidade binária e softmax para saídas categóricas mutuamente exclusivas são escolhas comuns.

$$
h_{l+1}=\phi(W_lh_l+b_l)
$$

A retropropagação aplica a regra da cadeia para calcular derivadas eficientemente pelo grafo computacional. Ela calcula gradientes; um otimizador os usa para atualizar parâmetros. Gradientes de minilotes aproximam o gradiente empírico completo, com variabilidade influenciada pela amostragem. Inicialização, escala de ativação, normalização e conexões residuais afetam a propagação do gradiente. Perda de treinamento pequena não estabelece representações úteis nem desempenho fora da distribuição de treinamento.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Vieses indutivos arquiteturais

A convolução compartilha filtros locais entre posições espaciais; a recorrência reutiliza uma transição de estado em entradas ordenadas. A atenção calcula uma combinação ponderada de valores usando escores derivados de consultas e chaves. A atenção por produto interno escalonado divide pela raiz quadrada da dimensão da chave dₖ e aplica softmax por linha. Sem informação posicional ou outra estrutura, a autoatenção isolada não codifica ordem sequencial. Máscaras podem restringir quais posições são visíveis.

$$
\operatorname{Attention}(Q,K,V)=\operatorname{softmax}\left(\frac{QK^T}{\sqrt{d_k}}\right)V
$$

O aprendizado por transferência reutiliza representações aprendidas em uma tarefa ou distribuição de origem; o ajuste fino adapta parâmetros. A transferência negativa continua possível quando domínios diferem. Regularização, dropout, aumento de dados e parada antecipada alteram treinamento ou seleção do modelo; a parada antecipada exige sinal de validação distinto do teste final. Compare com referências mais simples e considere recursos computacionais e variabilidade entre treinamentos.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: passo de gradiente

Para uma observação escalar sintética x=2, y=1, seja a previsão wx e a perda L=(wx−y)²/2. Em w=0,25 a previsão é 0,5, a perda é 0,125 e o gradiente é (wx−y)x=−1. Um passo de gradiente com taxa de aprendizagem 0,1 dá w=0,35, previsão 0,7 e perda 0,045. A perda diminui neste exemplo; disso não decorre afirmação sobre generalização. Para redes profundas não convexas, a mesma regra local não garante descida para passos arbitrários nem otimalidade global.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Mathematical-Foundations-pt-BR)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Model-Validation-pt-BR)
- [Visão Computacional](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Computer-Vision-pt-BR)
- [Processamento de Linguagem Natural](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Natural-Language-Processing-pt-BR)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Prince, S. J. D. (2023). *Understanding Deep Learning*. MIT Press. [Fonte](https://mitpress.mit.edu/9780262048644/understanding-deep-learning/)
- Deisenroth, M. P.; Faisal, A. A.; Ong, C. S. (2020). *Mathematics for Machine Learning*. Cambridge University Press. [Fonte](https://doi.org/10.1017/9781108679930)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
