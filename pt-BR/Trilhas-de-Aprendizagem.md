<a id="wiki-top"></a>

<p align="right"><em>Competências e relações de pré-requisitos</em></p>

---

### Competências fundamentais

Comece por representação matemática, probabilidade e raciocínio computacional. O estudante deve distinguir observação de variável, expressar transformação linear, raciocinar sobre probabilidades condicionais, explicar estatística amostral e projetar algoritmo testável. Esses temas se reforçam: operações vetoriais expressam conjuntos de dados, probabilidade descreve incerteza e programação implementa cálculos. Trabalhe com exemplos pequenos verificáveis manualmente antes de usar métodos automatizados.

O progresso é demonstrado explicando hipóteses e derivando um resultado, não completando quantidade fixa de tutoriais. Uma autoavaliação útil é calcular probabilidade condicional em tabela de contingência, implementar média com tratamento explícito de valores ausentes e explicar como mudança de unidades afeta um procedimento baseado em distância.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Competências analíticas

Combine mensuração, análise exploratória, modelagem de dados e desenho científico. Explique a unidade de análise, detecte uma junção que duplica observações, compare taxas com denominadores consistentes e distinga predição de identificação causal. Em seguida, formule modelo simples, escolha perda e protocolo de avaliação, inspecione resíduos e quantifique incerteza. Um resultado negativo válido é preferível a escore impressionante obtido por avaliação contaminada.

O grafo de dependências é conceitual, não cronograma rígido. Quem já conhece cálculo pode estudar probabilidade e desenho de bancos simultaneamente. A análise causal se beneficia de inferência estatística e desenho de pesquisa; a modelagem preditiva se beneficia de otimização matemática, preparação de dados e validação independente.

```mermaid
flowchart TD
    M["Matemática"]
    S["Probabilidade e estatística"]
    P["Programação"]
    D["Análise de dados e bancos"]
    R["Desenho de pesquisa"]
    C["Análise causal"]
    F["Modelagem preditiva"]
    V["Validação independente"]
    T["Domínios especializados"]
    M --> F
    S --> R
    S --> F
    P --> D
    D --> F
    D --> R
    R --> C
    F --> V
    V --> T
    C --> T
```

As setas indicam pré-requisitos conceituais úteis, não uma ordem obrigatória de disciplinas. A tabela abaixo oferece uma alternativa textual e inclui percursos paralelos.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Trilhas especializadas e autoavaliação

| Trilha | Pré-requisitos | Evidência de competência |
|---|---|---|
| Análise estatística | Probabilidade, mensuração, desenho de pesquisa | Justificar um estimando e intervalo de incerteza |
| Modelagem preditiva | Matemática, programação, preparação de dados | Comparar referência simples com modelo validado |
| Linguagem e texto | Programação, probabilidade, ML | Avaliar representação textual e erros específicos da tarefa |
| Aprendizado profundo e visão | Álgebra linear, derivadas, ML | Explicar gradiente e métrica de tarefa visual |
| Recomendação | ML, probabilidade, modelos de dados | Avaliar rankings com conjunto de candidatos significativo |
| Engenharia de dados | Programação, bancos de dados | Demonstrar integridade sob particionamento e retentativas |

A responsabilidade científica é transversal, não unidade final opcional. Para cada trilha, indique quem e o que os dados representam, que evidência falta e como uma conclusão pode falhar em condições diferentes. Use o índice conceitual para revisitar pré-requisitos em vez de memorizar nomes de métodos.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Matemáticos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Matem%C3%A1ticos)
- [Probabilidade e Inferência Estatística](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica)
- [Fundamentos Computacionais e Programação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Computacionais-e-Programa%C3%A7%C3%A3o)
- [Análise e Visualização de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/An%C3%A1lise-e-Visualiza%C3%A7%C3%A3o-de-Dados)
- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina)
- [Processamento de Linguagem Natural](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Processamento-de-Linguagem-Natural)
- [Visão Computacional](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Vis%C3%A3o-Computacional)
- [Sistemas de Recomendação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sistemas-de-Recomenda%C3%A7%C3%A3o)
- [Big Data e Processamento Distribuído](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Big-Data-e-Processamento-Distribu%C3%ADdo)
- [Enciclopédia Conceitual](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Enciclop%C3%A9dia-Conceitual)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- ACM Data Science Task Force (2021). *Computing Competencies for Undergraduate Data Science Curricula*. [Fonte](https://doi.org/10.1145/3453538)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
