<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Natural-Language-Processing">English</a></p>

*Representação textual, modelos sequenciais e avaliação*

## Estrutura linguística e representação

A linguagem codifica significado por forma, contexto, composição e convenções. A tokenização mapeia texto para unidades como palavras, caracteres ou subpalavras; a normalização pode descartar distinções de caixa, acentos ou pontuação. Tais escolhas dependem da tarefa e do idioma. Stemming usa regras para reduzir formas, enquanto lematização busca uma forma de dicionário condicionada à análise linguística. Nenhuma garante equivalência semântica.

Uma representação bag-of-words conta tokens e ignora sua ordem. TF–IDF enfatiza termos frequentes em um documento, mas menos disseminados no corpus. Para um corpus de N documentos e termo t presente em df(t)>0 deles, uma frequência inversa de documentos simples é log(N/df(t)); variantes diferem em suavização e normalização. Ajuste vocabulário e estatísticas do corpus apenas em dados de treinamento apropriados. Representações lexicais esparsas são eficientes e interpretáveis; embeddings posicionam tokens ou documentos em um espaço contínuo aprendido, cuja distância reflete objetivos de treinamento.

$$
\mathrm{tfidf}(t,d)=\mathrm{tf}(t,d)\log\frac{N}{df(t)}
$$

**Onde:**

- $\mathrm{tfidf}(t,d)$: peso de frequência do termo e frequência inversa de documentos.
- $t$: termo.
- $d$: documento.
- $\mathrm{tf}(t,d)$: frequência do termo t no documento d.
- $N$: número de documentos no corpus.
- $df(t)$: número de documentos que contêm o termo.
- $\log$: logaritmo, que atribui maior peso a termos mais raros.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/lengths.pt-BR.svg" alt="Comprimento das palavras em dois vocabulários de jogo" width="720">
</p>

*Figura 1 — As duas listas têm pico em oito letras, mas diferem nas proporções de palavras mais curtas. A seleção do vocabulário limita as conclusões sobre cada idioma.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/python_hangman_game/outputs/figures/pt-BR/lengths.json).

## Modelagem e avaliação

A modelagem de linguagem atribui probabilidades a sequências de tokens. Compare a probabilidade da mesma palavra após dois inícios de frase diferentes.

A classificação atribui rótulos a documentos ou trechos; rotulação sequencial atribui rótulos a posições; recuperação ordena itens relevantes; geração prediz sequências condicionadas ao contexto. Modelos de linguagem estimam distribuições condicionais de tokens. Arquiteturas recorrentes mantêm estado entre posições; arquiteturas de atenção ponderam interações entre posições. Embeddings contextuais permitem representar o mesmo token de modo diferente em frases distintas. Verossimilhança ou fluência não estabelece verdade, fidelidade semântica ou comportamento seguro.

Avalie conforme a tarefa: precisão e revocação por classe para classificação, correspondência de trechos para extração, relevância ordenada para recuperação e avaliação semântica e factual adequada à tarefa para geração. Perplexidade depende da tokenização e da distribuição de avaliação; comparações entre tokenizações incompatíveis podem enganar. Controle documentos quase duplicados, sobreposição de autores e períodos, variação linguística e ambiguidade de anotação. Relate desempenho por subgrupos pertinentes, não apenas um agregado.

## Exemplo resolvido: evidência lexical

Em um corpus sintético de 10 documentos, um termo ocorre em 2 documentos e aparece 3 vezes em um deles. Usando contagem bruta e logaritmo natural, seu peso TF–IDF nesse documento é 3 log(5)≈4,83. Um termo presente nos 10 documentos recebe frequência inversa zero sob essa definição sem suavização. O resultado expressa uma estatística relativa ao corpus, não importância semântica: negação, citação e ironia podem inverter o significado sem mudar a contagem de um termo-chave.

Para reproduzir 4,83, confira se a implementação suaviza as frequências documentais, soma uma constante ao IDF ou normaliza o vetor do documento. Por exemplo, substituir 10/2 por 11/3 altera o logaritmo antes mesmo da normalização.

Com frequência bruta e sem normalização vetorial, somar 1 ao IDF sem suavização resulta em 3 × [1 + ln(10/2)] ≈ 7,83. Aplicar também a suavização resulta em 3 × [1 + ln(11/3)] ≈ 6,90. Essas convenções explicam por que desativar apenas a suavização não necessariamente reproduz 4,83. Para obter a coordenada normalizada pela norma L2, divida pela norma do vetor ponderado completo do documento; são necessários os pesos dos demais termos.

## Teste um par mínimo

Compare “o atendimento foi bom” com “o atendimento nunca foi bom”. “Bom” aparece uma vez nas duas avaliações. Qual palavra muda o sentido? Uma regra que elimina “nunca” pode tornar as entradas idênticas. Inspecione os tokens antes de comparar uma referência lexical com um codificador contextual. Mantenha paráfrases da mesma avaliação na mesma partição.

Continue em [IA Generativa e Grandes Modelos de Linguagem](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/IA-Generativa-e-Grandes-Modelos-de-Linguagem).

## Artigos relacionados

- [Aprendizado de Máquina](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-de-M%C3%A1quina)
- [Aprendizado Profundo](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Aprendizado-Profundo)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)

## Materiais de estudo

- **Guia técnico** · [06_bow_tfidf_ngramas.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/reference_materials/06_bow_tfidf_ngramas.pdf)
- **Notebook prático** · [06_bow_tfidf_ngramas.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/06_bow_tfidf_ngramas.ipynb)

**Aprofundamento** · [12_transformers_atencao_bert.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/06_natural_language_processing/12_transformers_atencao_bert.ipynb)

## Referências

- Jurafsky, D.; Martin, J. H. *Speech and Language Processing*. 3. ed., versão preliminar online de 19 de agosto de 2026 (acesso em 9 de dezembro de 2026). [web.stanford.edu](https://web.stanford.edu/~jurafsky/slp3/)

[↑ Voltar ao topo](#wiki-top)
