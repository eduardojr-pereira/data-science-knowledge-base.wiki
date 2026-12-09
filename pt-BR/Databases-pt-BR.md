<a id="wiki-top"></a>

<div align="center">

# Bancos de Dados Relacionais e NoSQL

*Modelos de dados, integridade e transações*

</div>

---

### Modelos de dados e integridade

Um banco relacional representa informação por relações com atributos e tuplas. Chaves distinguem entidades; chaves estrangeiras restringem referências; dependências funcionais expressam como atributos determinam outros. A normalização separa fatos com dependências distintas para reduzir redundância e anomalias de atualização. A terceira forma normal e a forma normal de Boyce–Codd usam dependências funcionais sob condições diferentes; a decomposição deve preservar informação por junções sem perda, e preservar dependências é propriedade distinta. A desnormalização pode favorecer uma carga de trabalho medida, mas introduz obrigações explícitas de consistência.

Uma consulta expressa operações como seleção, projeção, junções e agregação. SQL frequentemente usa multiconjuntos em vez de conjuntos puros; NULL introduz lógica de três valores. Contar linhas difere de contar valores não nulos, e uma junção externa pode introduzir nulos. Uma consulta pode executar com sucesso e mudar silenciosamente a unidade de análise por uma junção um-para-muitos. Cardinalidade e restrições devem ser verificadas como controles científicos de qualidade de dados.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Transações e modelos alternativos

ACID descreve atomicidade, consistência com invariantes, isolamento e durabilidade. Níveis de isolamento diferem nas anomalias concorrentes que evitam; a serializabilidade exige resultados equivalentes a alguma ordem serial de transações. Índices trocam sobrecarga de escrita e armazenamento por eficiência de acesso; planejadores escolhem estratégias físicas de execução segundo estatísticas e operadores disponíveis.

Armazenamentos chave-valor priorizam busca por chave; bancos de documentos representam registros aninhados; bancos de grafos explicitam travessias; modelos de colunas largas organizam dados por padrões de acesso. NoSQL não implica ausência de esquema, transações ou consistência. Escolha segundo caminhos de acesso, restrições, concorrência e comportamento diante de falhas, não uma hierarquia universal de tecnologias. Garantias distribuídas são tratadas no artigo sobre processamento distribuído.

Atomicidade significa que uma transação produz efeito integralmente ou não produz efeito. Consistência significa que uma transação corretamente especificada preserva invariantes exigidos a partir de um estado inicial válido. Isolamento rege quais efeitos de transações concorrentes podem ser observados, e durabilidade significa que os efeitos confirmados sobrevivem às falhas cobertas pela garantia do sistema. ACID não garante que a lógica da aplicação expresse as regras científicas ou de negócio corretas.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: multiplicação por junção

Um cliente tem dois pedidos de 40 e 60 unidades. O mesmo cliente tem três chamados de suporte. Juntar pedidos e chamados pelo cliente produz seis linhas: cada pedido aparece três vezes, de modo que a soma ingênua é 300 em vez de 100. Agregue pedidos e chamados independentemente no nível do cliente antes da junção quando totais por cliente forem o alvo. Verifique unicidade e conservação de totais significativos. Um DISTINCT apenas sobre o valor não é reparo geral: pedidos distintos podem ter valores iguais.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Computacionais e Programação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Computational-Foundations-pt-BR)
- [Análise e Visualização de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Data-Analysis-and-Visualization-pt-BR)
- [Big Data e Processamento Distribuído](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Distributed-Processing-pt-BR)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Silberschatz, A.; Korth, H. F.; Sudarshan, S. *Database System Concepts*. 7th ed. [Fonte](https://www.db-book.com/index.html)
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [Fonte](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
