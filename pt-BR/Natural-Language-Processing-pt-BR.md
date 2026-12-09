<a id="wiki-top"></a>

<div align="center">

# Processamento de Linguagem Natural

*Representação textual, modelos sequenciais e avaliação*

</div>

---

### Estrutura linguística e representação

A linguagem codifica significado por forma, contexto, composição e convenções. A tokenização mapeia texto para unidades como palavras, caracteres ou subpalavras; a normalização pode descartar distinções de caixa, acentos ou pontuação. Tais escolhas dependem da tarefa e do idioma. Stemming usa regras para reduzir formas, enquanto lematização busca uma forma de dicionário condicionada à análise linguística. Nenhuma garante equivalência semântica.

Uma representação bag-of-words conta tokens e ignora sua ordem. TF–IDF enfatiza termos frequentes em um documento, mas menos disseminados no corpus. Para um corpus de N documentos e termo t presente em df(t)>0 deles, uma frequência inversa de documentos simples é log(N/df(t)); variantes diferem em suavização e normalização. Ajuste vocabulário e estatísticas do corpus apenas em dados de treinamento apropriados. Representações lexicais esparsas são eficientes e interpretáveis; embeddings posicionam tokens ou documentos em um espaço contínuo aprendido, cuja distância reflete objetivos de treinamento.

$$
\operatorname{tfidf}(t,d)=\operatorname{tf}(t,d)\log\frac{N}{df(t)}
$$

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Modelagem e avaliação

A classificação atribui rótulos a documentos ou trechos; rotulação sequencial atribui rótulos a posições; recuperação ordena itens relevantes; geração prediz sequências condicionadas ao contexto. Modelos de linguagem estimam distribuições condicionais de tokens. Arquiteturas recorrentes mantêm estado entre posições; arquiteturas de atenção ponderam interações entre posições. Embeddings contextuais permitem representar o mesmo token de modo diferente em frases distintas. Verossimilhança ou fluência não estabelece verdade, fidelidade semântica ou comportamento seguro.

Avalie conforme a tarefa: precisão e revocação por classe para classificação, correspondência de trechos para extração, relevância ordenada para recuperação e avaliação semântica e factual adequada à tarefa para geração. Perplexidade depende da tokenização e da distribuição de avaliação; comparações entre tokenizações incompatíveis podem enganar. Controle documentos quase duplicados, sobreposição de autores e períodos, variação linguística e ambiguidade de anotação. Relate desempenho por subgrupos pertinentes, não apenas um agregado.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: evidência lexical

Em um corpus sintético de 10 documentos, um termo ocorre em 2 documentos e aparece 3 vezes em um deles. Usando contagem bruta e logaritmo natural, seu peso TF–IDF nesse documento é 3 log(5)≈4,83. Um termo presente nos 10 documentos recebe frequência inversa zero sob essa definição sem suavização. O resultado expressa uma estatística relativa ao corpus, não importância semântica: negação, citação e ironia podem inverter o significado sem mudar a contagem de um termo-chave.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Machine-Learning-pt-BR)
- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Deep-Learning-pt-BR)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Model-Validation-pt-BR)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Jurafsky, D.; Martin, J. H. *Speech and Language Processing*. 3. ed., versão preliminar online de 19 de agosto de 2026 (acesso em 9 de dezembro de 2026). [Fonte](https://web.stanford.edu/~jurafsky/slp3/)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
