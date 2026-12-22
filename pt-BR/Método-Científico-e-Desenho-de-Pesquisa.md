<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Research-Design">English</a></p>

*Perguntas, amostragem, identificação e efeitos causais*

## Perguntas e populações de estudo

Uma pergunta científica especifica fenômeno, população, desfecho, comparação e período. Perguntas descritivas, preditivas e causais diferem nas afirmações que seus desenhos sustentam. Formule uma hipótese que possa ser contrariada por observações; documente separadamente decisões tomadas após examinar os desfechos e aquelas tomadas previamente. A exploração gera hipóteses; a confirmação exige evidência que não tenha sido consumida pelo mesmo processo de seleção.

Quem pode entrar na amostra? A base amostral é a lista ou o mecanismo operacional pelo qual unidades elegíveis da população podem ser selecionadas. Defina os critérios de inclusão, a unidade de observação e a unidade de análise. A amostragem probabilística permite inferência baseada no desenho quando as probabilidades de inclusão e o desenho são respeitados. A amostragem por conveniência pode introduzir viés de seleção; aumentar seu tamanho reduz parte da variação aleatória, mas não corrige subcobertura sistemática. Desenhos estratificados, por conglomerados e com medidas repetidas exigem estimadores e métodos de incerteza adequados à dependência e aos pesos. A amostragem aleatória favorece a generalização populacional; a alocação aleatória de tratamento favorece a comparabilidade causal. Não são intercambiáveis.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/sample-flow.pt-BR.svg" alt="Registros da pesquisa de trabalho após cada filtro de elegibilidade" width="720">
</p>

*Figura 1 — A maior redução ocorre ao restringir a amostra às pessoas ocupadas. A estimativa de rendimento passa a responder a uma pergunta sobre essa população.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/labor_market_and_wage_modeling/outputs/figures/pt-BR/sample_flow.json).

## Identificação causal

O confundimento pode surgir quando a experiência prévia influencia tanto a matrícula quanto a renda posterior. Compare os grupos antes do início do curso.

Sejam Y(1) e Y(0) os desfechos potenciais para uma intervenção bem definida e seu comparador. O efeito médio do tratamento é a diferença esperada entre eles. Para uma unidade, observa-se apenas o desfecho sob a intervenção realizada. Sob consistência, permutabilidade (exchangeability) e positividade, um contraste observacional ajustado por covariáveis pré-tratamento adequadas pode identificar o efeito. Essas hipóteses são científicas e não podem ser estabelecidas apenas pela acurácia preditiva. Interferência entre unidades exige extensão explícita da definição de tratamento e das hipóteses.

$$
\mathrm{ATE}=\mathbb{E}[Y(1)-Y(0)]
$$

**Onde:**

- $\mathrm{ATE}$: efeito médio do tratamento na população-alvo.
- $\mathbb{E}$: operador de esperança matemática.
- $Y(1)$: desfecho potencial sob tratamento.
- $Y(0)$: desfecho potencial sem tratamento.

Um confundidor é uma causa comum do tratamento e do desfecho em um modelo causal. Um colisor é um efeito comum de duas variáveis em um caminho causal; condicionar a ele pode abrir um caminho antes bloqueado e induzir associação. Um mediador está em um caminho causal entre tratamento e desfecho; ajustar por ele pode mudar o efeito-alvo. Um diagrama causal ajuda a explicitar essas hipóteses. A randomização elimina diferenças sistemáticas de alocação em esperança, mas não garante grupos realizados idênticos, adesão, acompanhamento completo ou validade externa. Suponha que cada estudante seja alocado por sorteio a um de dois formatos de curso. Tanto o formato atribuído quanto a motivação prévia afetam a probabilidade de concluir o curso. Entre os concluintes, o formato e a motivação podem estar associados mesmo com a alocação aleatória. A conclusão é o colisor.

## Exemplo resolvido: comparação randomizada

Em um experimento hipotético, 100 unidades são alocadas a cada grupo. Há 30 eventos no grupo da intervenção e 20 no comparador. A diferença de riscos estimada é 0,10 (10 pontos percentuais); a razão de riscos é 1,5. Com desfechos de Bernoulli independentes, o erro padrão aproximado calculado sem combinar as estimativas de variância dos grupos (variâncias não combinadas) da diferença de riscos é √(0,30×0,70/100+0,20×0,80/100)≈0,061. Um intervalo aproximado de 95% é de −0,019 a 0,219. A estimativa isolada não estabelece a direção do efeito com alta confiança; desfechos ausentes, agrupamentos ou desvios de protocolo podem mudar a análise. O exemplo é sintético.

## Planeje um teste A/B antes de olhar os resultados

Sorteie a versão por usuário e mantenha a atribuição nas visitas seguintes. Defina a conversão em sete dias como desfecho principal e escolha o efeito mínimo que justificaria uma decisão. Passar de 10% para 12% significa dois pontos percentuais ou 20% em termos relativos. Planeje o tamanho da amostra com a taxa inicial, o efeito alvo, o nível de significância e o poder desejado. Defina a regra de parada e garanta a janela completa aos dois grupos. Analise pela atribuição original, incluindo quem nunca abriu a tela nova.

Continue em [Inferência Causal e Econometria](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Infer%C3%AAncia-Causal-e-Econometria).

## Artigos relacionados

- [Probabilidade e Inferência Estatística](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Probabilidade-e-Infer%C3%AAncia-Estat%C3%ADstica)
- [Seleção de Métodos e Interpretação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sele%C3%A7%C3%A3o-de-M%C3%A9todos-e-Interpreta%C3%A7%C3%A3o)
- [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade)

## Materiais de estudo

- **Guia técnico** · [04_amostragem_e_experimentos.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/reference_materials/04_amostragem_e_experimentos.pdf)
- **Notebook prático** · [04_amostragem_e_experimentos.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/03_statistics/04_amostragem_e_experimentos.ipynb)

## Referências

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- Diez, D. M.; Çetinkaya-Rundel, M.; Barr, C. D. (2019). *OpenIntro Statistics*. 4th ed. [openintro.org](https://www.openintro.org/book/os/)

[↑ Voltar ao topo](#wiki-top)
