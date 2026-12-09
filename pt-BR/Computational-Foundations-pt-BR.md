<a id="wiki-top"></a>

<div align="center">

# Fundamentos Computacionais e Programação

*Algoritmos, abstrações e confiabilidade numérica*

</div>

---

### Estruturas de dados e contratos

A programação transforma um algoritmo conceitual em operações com entradas, saídas e invariantes definidos. Sequências preservam ordem; conjuntos representam pertencimento; mapeamentos associam chaves a valores; grafos representam relações. Uma estrutura de dados deve refletir as operações necessárias, não a popularidade de uma biblioteca. Mutabilidade e compartilhamento de referências importam: duas referências ao mesmo objeto mutável podem expor alterações entre cálculos aparentemente separados. Um invariante é uma propriedade que permanece verdadeira em pontos especificados de um algoritmo, como antes e depois de cada iteração de um laço. Uma função com contrato explícito torna as hipóteses testáveis e reduz estado oculto.

Um algoritmo numérico depende ainda de precisão finita, estouro numérico (overflow), subfluxo numérico (underflow, quando magnitudes muito pequenas perdem precisão ou são arredondadas a zero) e acumulação de erros de arredondamento. A igualdade em ponto flutuante não substitui universalmente uma tolerância adequada à quantidade e à sua escala. A aritmética inteira é exata apenas dentro do intervalo representado. A correção matemática de um algoritmo e a confiabilidade numérica da implementação são afirmações distintas.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Complexidade e verificação

A notação assintótica descreve o crescimento à medida que o tamanho da entrada aumenta. Uma varredura linear é O(n); uma busca binária em sequência ordenada de acesso aleatório é O(log n); a ordenação por comparações geralmente exige Ω(n log n) comparações no pior caso. Esses limites descrevem um modelo computacional, não tempo de relógio. Alocação de memória, localidade e distribuição das entradas podem dominar o desempenho real. A busca em tabela hash pode ter tempo esperado constante sob hipóteses adequadas de dispersão, mas não é garantia universal de pior caso.

Teste uma função com entradas vazias, unitárias, duplicadas, limítrofes e malformadas; teste também um invariante em muitas entradas válidas. Testes fornecem evidência sobre os casos especificados, não prova de ausência de defeitos. Uma prova de correção total pode estabelecer que as pré-condições inicializam o invariante, cada iteração o preserva, o invariante e a condição de saída implicam a pós-condição desejada e o algoritmo termina.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: agregação

Para calcular uma média em uma passagem, mantenha uma soma e uma contagem, atualizando ambas para cada valor válido. Para a sequência 2, 4, 9, o estado final é (15,3), portanto a média é 5. O invariante é que soma e contagem equivalem às do prefixo processado. O algoritmo usa O(n) operações e O(1) espaço auxiliar sob um modelo aritmético de largura fixa. A entrada vazia deve ser tratada explicitamente; a média sem observações é indefinida. Para entradas em ponto flutuante, a ordem da soma e a acumulação de erros merecem atenção.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Mathematical-Foundations-pt-BR)
- [Bancos de Dados Relacionais e NoSQL](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Databases-pt-BR)
- [Big Data e Processamento Distribuído](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Distributed-Processing-pt-BR)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Cormen, T. H.; Leiserson, C. E.; Rivest, R. L.; Stein, C. (2022). *Introduction to Algorithms*. 4th ed. MIT Press. [Fonte](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- ACM Data Science Task Force (2021). *Computing Competencies for Undergraduate Data Science Curricula*. [Fonte](https://doi.org/10.1145/3453538)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
