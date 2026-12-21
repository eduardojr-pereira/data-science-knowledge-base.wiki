<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Recommender-Systems">English</a></p>

*Preferências, representações e decisões ordenadas*

[Formulação do problema](#part-1) · [Feedback e representação](#part-2) · [Principais famílias de métodos](#part-3) · [Similaridade e fatores latentes](#part-4) · [Recuperação, ordenação e avaliação](#part-5) · [Exemplo resolvido: ordenação de livros](#part-6) · [Limitações científicas e práticas](#part-7) · [Meça exposição junto com relevância](#part-8) · [Referências](#part-9)

<a id="part-1"></a>

## Formulação do problema

Um sistema de recomendação seleciona e ordena itens para um usuário ou contexto a partir de uma coleção potencialmente extensa. Diferencia-se da classificação convencional porque a decisão geralmente envolve uma lista de alternativas concorrentes, e os resultados relevantes dependem de exposição, contexto e preferências. Aplicações incluem livros, produtos, materiais educacionais e literatura científica.

Sejam $U$ um conjunto de usuários, $I$ um conjunto de itens, $c$ um contexto e $s(u,i,c)$ um escore. Dado um conjunto de candidatos elegíveis $C(u,c)\subseteq I$, uma regra top $K$ básica ordena os candidatos pelo escore e retorna os primeiros $K$. Na prática, restrições de elegibilidade, diversidade, atualidade e outros objetivos podem alterar a ordenação. Um escore não é necessariamente uma probabilidade calibrada nem uma medida de benefício causal.

<a id="part-2"></a>

## Feedback e representação

O feedback explícito inclui avaliações e preferências declaradas. O feedback implícito inclui cliques, tempo de leitura, compras e outras interações observadas. Uma interação ausente geralmente não evidencia desagrado: o usuário pode nunca ter visto o item. Exposição e posição influenciam, portanto, os dados usados para aprender preferências. A matriz usuário–item costuma ser esparsa, e o objetivo de aprendizagem deve distinguir observações ausentes de respostas negativas medidas.

<a id="part-3"></a>

## Principais famílias de métodos

| Família | Sinal principal | Limitação principal |
|---|---|---|
| Popularidade | Contagens agregadas de interações | Personalização limitada, viés de exposição |
| Baseada em conteúdo | Atributos dos itens e perfis dos usuários | Qualidade dos atributos, escopo restrito |
| Filtragem colaborativa | Similaridade dos históricos de interação | Esparsidade e cold start |
| Modelos de fatores latentes | Representações aprendidas de usuários e itens | Requer dados de interação; interpretação limitada |
| Contextual e sequencial | Tempo, contexto e ordem das interações | Mudança de distribuição e vazamento temporal |
| Híbridos, neurais e baseados em grafos | Múltiplos sinais ou estrutura relacional | Complexidade, avaliação e custo computacional |

Essas categorias se sobrepõem. Um modelo neural pode ser colaborativo, baseado em conteúdo ou híbrido; um modelo sequencial pode empregar fatores latentes ou atenção. Uma arquitetura mais complexa não é automaticamente uma regra de recomendação superior.

A filtragem baseada em conteúdo associa atributos dos itens a uma representação do usuário ou contexto. A filtragem colaborativa utiliza padrões de interações entre usuários e itens, de modo que preferências inferidas de outras interações possam orientar a ordenação mesmo sem atributos explícitos dos itens. A distinção diz respeito à informação utilizada, não a uma função de similaridade ou arquitetura específica.

<a id="part-4"></a>

## Similaridade e fatores latentes

Para dois vetores de atributos não nulos $a,b$, a similaridade cosseno é

$$
\cos(a,b)=\frac{a^\top b}{\|a\|_2\|b\|_2}.
$$

O valor é indefinido para um vetor de norma zero. Na recomendação baseada em conteúdo, os vetores podem representar atributos de itens; na filtragem colaborativa, podem representar padrões de interação. Poucas observações compartilhadas tornam as estimativas de similaridade instáveis, e uma similaridade bruta não é necessariamente uma probabilidade.

Um modelo comum de fatores para avaliações explícitas representa a avaliação prevista como

$$
\widehat r_{ui}=\mu+b_u+b_i+p_u^\top q_i,
$$

em que $\mu$ é um intercepto global, $b_u,b_i$ são vieses de usuário e item, e $p_u,q_i$ são vetores latentes. Para os pares de avaliações observadas $\Omega$, um objetivo regularizado ilustrativo é

$$
\min\sum_{(u,i)\in\Omega}(r_{ui}-\widehat r_{ui})^2+\lambda\left(\sum_u(\|p_u\|_2^2+b_u^2)+\sum_i(\|q_i\|_2^2+b_i^2)\right).
$$

Aqui $\lambda\geq0$ controla a penalização. O intercepto não é penalizado nessa formulação. Esse objetivo ajusta avaliações numéricas observadas; feedback implícito e ranking frequentemente exigem outros objetivos. Coordenadas latentes não precisam corresponder a preferências humanas nomeadas (Koren, Bell e Volinsky, 2009).

<a id="part-5"></a>

## Recuperação, ordenação e avaliação

Em escala, recuperar um conjunto manejável de candidatos e então ordená-lo é um desenho comum. A recuperação de candidatos limita o que um ordenador pode recuperar: se um item relevante for omitido, a reordenação não poderá fazê-lo aparecer. A avaliação deve especificar universo de candidatos, filtros de elegibilidade, definição de feedback, horizonte temporal e eventual amostragem de negativos. Resultados obtidos com diferentes conjuntos de candidatos podem não ser diretamente comparáveis.

Sejam $A_K$ o conjunto recomendado de $K$ itens distintos e $G$ o conjunto considerado relevante segundo um protocolo declarado de avaliação. Para $G$ não vazio,

$$
\mathrm{Precision@K}=\frac{|A_K\cap G|}{K},\qquad
\mathrm{Recall@K}=\frac{|A_K\cap G|}{|G|}.
$$

As fórmulas pressupõem lista de comprimento $K>0$; listas menores exigem uma convenção explícita. Para premiar posições mais altas, define-se o ganho cumulativo descontado com relevância graduada não negativa $g_j$,

$$
DCG@K=\sum_{j=1}^{K}\frac{2^{g_j}-1}{\log_2(j+1)},\qquad NDCG@K=\frac{DCG@K}{IDCG@K},
$$

em que $IDCG@K$ é o ganho da ordenação ideal sob os mesmos julgamentos de relevância. Ganho ideal nulo exige convenção de apresentação. O NDCG depende das escolhas de ganho e desconto; não é uma medida completa do bem-estar do usuário.

<a id="part-6"></a>

## Exemplo resolvido: ordenação de livros

Considere uma lista ilustrativa de três recomendações $(A,B,C)$ e um conjunto julgado relevante $G=\{A,C,D\}$. Precisão e revocação em três são ambas $2/3$. Com ganhos binários, a ordenação tem $DCG@3=1+0+1/2=1,5$. A ordenação ideal tem $IDCG@3=1+1/\log_2(3)+1/2\approx2,13093$, logo $NDCG@3\approx0,704$. Se a ordem mudar para $(A,C,B)$, precisão e revocação permanecem iguais, mas o NDCG sobe para aproximadamente $0,765$, pois o segundo item relevante passa da terceira para a segunda posição. Todos os rótulos são sintéticos e totalmente especificados para ensino; registros reais raramente fornecem julgamentos completos de relevância.

<a id="part-7"></a>

## Limitações científicas e práticas

O cold start ocorre quando novos usuários ou itens têm histórico insuficiente de interações. Atributos de conteúdo, preferências explícitas e referências não personalizadas cuidadosamente escolhidas podem ajudar, mas introduzir outros vieses. Popularidade histórica pode reforçar a exposição existente; otimizar cliques de curto prazo pode conflitar com utilidade de longo prazo, novidade ou diversidade. Cobertura mede a representação do catálogo, diversidade mede dissimilaridade dentro ou entre listas (conforme a definição), e novidade mede desconhecimento prévio sob uma referência declarada. Essas medidas devem ser apresentadas com definições exatas e compromissos envolvidos.

A avaliação offline testa o desempenho sob um protocolo observacional especificado, não estima causalmente o efeito de exibir recomendações. Divisões temporais podem reduzir vazamento de informações futuras, mas não eliminam o viés de exposição. Experimentos aleatorizados online podem estimar efeitos causais sob os pressupostos do desenho e salvaguardas apropriadas. Consulte [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos) para princípios gerais de seleção e vazamento. Privacidade, explicabilidade e efeitos sobre as partes interessadas permanecem dimensões separadas da avaliação (Ricci, Rokach e Shapira, 2022).

<a id="part-8"></a>

## Meça exposição junto com relevância

Dois sistemas podem alcançar pontuações semelhantes e expor catálogos muito diferentes. Se dez usuários recebem cinco itens cada e aparecem apenas oito títulos distintos entre 100 elegíveis, a cobertura do catálogo é 8%. Compare com a concentração de popularidade. Títulos sem exposição têm menos oportunidades de receber avaliações, o que pode reforçar sua exclusão em treinos futuros.

Continue em [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos).

## Materiais de estudo

- **Guia técnico** · [12_metricas_ranking.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/reference_materials/12_metricas_ranking.pdf)
- **Notebook prático** · [12_metricas_ranking.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/09_recommender_systems/12_metricas_ranking.ipynb)

<a id="part-9"></a>

## Referências

- Ricci, Rokach e Shapira (orgs.) (2022). *Recommender Systems Handbook*. [DOI](https://doi.org/10.1007/978-1-0716-2197-4).
- Koren, Bell e Volinsky (2009). Matrix factorization techniques for recommender systems. *Computer*, 42(8), 30–37. [DOI](https://doi.org/10.1109/MC.2009.263).

[↑ Voltar ao topo](#wiki-top)
