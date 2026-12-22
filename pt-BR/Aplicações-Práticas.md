<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Practical-Applications">English</a></p>

*Estudos ilustrativos independentes e escolhas metodológicas*

## Economia e finanças

Considere um estudo fictício de triagem de crédito. Uma instituição quer estimar a probabilidade de um desfecho adverso em um horizonte definido. Para quais solicitantes ela consegue observar esse desfecho? A unidade é a solicitação no momento da decisão; entradas devem estar disponíveis nesse momento. Uma avaliação temporalmente posterior representa melhor o uso prospectivo do que uma divisão aleatória se políticas e condições econômicas evoluem. O desfecho é influenciado pela seleção de solicitantes aprovados, de modo que desfechos observados apenas entre aprovados podem não identificar risco em todos os solicitantes. Calibração, custo decisório esperado e desempenho por subgrupo importam; associação preditiva entre renda e desfecho não estabelece efeito de elevar renda. Trata-se de exemplo metodológico, não evidência sobre credor real.

Para análise salarial, defina se o alvo é contraste populacional descritivo, salário condicional preditivo ou efeito causal da escolaridade. As mesmas covariáveis não justificam todos os alvos. Pesos amostrais, seleção no emprego e confundidores omitidos podem importar. Evite interpretar coeficiente salarial ajustado como causal sem hipóteses de identificação.

## Saúde e ciências sociais

Um modelo hipotético de triagem prediz se indivíduos necessitam de avaliação adicional. Separe indivíduos, em vez de medidas individuais, entre treinamento e avaliação e diferencie população de desenvolvimento da população-alvo. Em cenário de baixa prevalência, um modelo pode obter alta acurácia prevendo ausência para todos. Relate sensibilidade, especificidade, valores preditivos, calibração e consequências do acompanhamento; o uso do modelo exige validação independente específica do domínio.

Em estudo hipotético de programa público, desfechos podem diferir porque beneficiários foram selecionados por necessidade, não por alocação aleatória. Comparar médias de beneficiários e não beneficiários, portanto, pode não identificar o efeito do programa. Especifique elegibilidade, temporalidade, comparação, possíveis confundimento e interferência. Se hipóteses de identificação não puderem ser defendidas, relate associação descritiva com limitações em vez de afirmação causal.

## Indústria e pesquisa científica

Na manutenção preditiva, um evento pode ocorrer após várias leituras correlacionadas de sensores da mesma máquina. Divisões aleatórias por linha podem expor o modelo à mesma máquina ou episódio de falha em ambos os lados. Defina horizonte de previsão, censura, antecedência operacional e custo de alarmes falsos. Compare com limiar simples ou referência de persistência; avalie por máquina e tempo conforme a pergunta de implantação.

Em pesquisa baseada em imagens, um método de segmentação pode ter escores semelhantes de sobreposição em duas amostras, mas falhar perto de fronteira cientificamente importante em uma. Valide na unidade experimental correta, quantifique variabilidade de anotação e inspecione estrutura dos erros. Para todos os casos, arquive pergunta, definições de dados, desenho de avaliação, resultados, limitações e via independente de validação. Os exemplos deste artigo são exercícios de raciocínio sintético e não relatam desempenho empírico.

## Investigue a evolução da remuneração horária média

Suponha que a remuneração horária média passe de 20 para 22 em uma pesquisa. Confira a base de preços e a definição das horas antes de calcular o crescimento. Recalcule a média final com as participações ocupacionais iniciais. Se a média ajustada for 20,5, o crescimento observado de 10% cai para 2,5% com composição fixa. Essa decomposição fictícia depende dos pesos de referência e não identifica o efeito de mudar de ocupação.

Por exemplo, considere duas ocupações com remuneração horária inicial de 15 e 25 e participações iguais de 50%. As remunerações finais são 15,5 e 25,5, com participações de 35% e 65%. A média inicial é 20, a final é 22 e a final com as participações iniciais é 20,5. O aumento de 2 se decompõe em 0,5 com participações fixas e 1,5 pela mudança de composição avaliada às remunerações finais. Em relação à média inicial, são 2,5 e 7,5 pontos percentuais de crescimento. Nenhum componente identifica um efeito causal individual.

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/eduardojr-pereira/data-science-knowledge-base/assets/hourly-means.pt-BR.svg" alt="Rendimento horário ponderado por sexo e região no Brasil" width="720">
</p>

*Figura 1 — Este recorte transversal compara médias de grupos e seus intervalos de confiança. A média nacional de R$ 22,60 por hora resume toda a amostra, incluindo os grupos apresentados.* [Fonte](https://github.com/eduardojr-pereira/data-science-portfolio/blob/2ab80213c2b64f609a3f21fe3b49cfc4742ed2b3/projects/labor_market_and_wage_modeling/outputs/figures/pt-BR/hourly_means.json).

Continue em [Inferência Causal e Econometria](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Infer%C3%AAncia-Causal-e-Econometria).

## Artigos relacionados

- [Método Científico e Desenho de Pesquisa](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/M%C3%A9todo-Cient%C3%ADfico-e-Desenho-de-Pesquisa)
- [Seleção de Métodos e Interpretação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Sele%C3%A7%C3%A3o-de-M%C3%A9todos-e-Interpreta%C3%A7%C3%A3o)
- [Validação e Avaliação de Modelos](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Valida%C3%A7%C3%A3o-e-Avalia%C3%A7%C3%A3o-de-Modelos)
- [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade)

Explore o [Portfólio](https://eduardojr-pereira.github.io/data-science-portfolio/) e confira como um projeto define a população e a métrica de avaliação.

## Materiais de estudo

- **Guia técnico** · [06_analises_praticas_e_interpretacao.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/06_analises_praticas_e_interpretacao.pdf)
- **Notebook prático** · [06_analises_praticas_e_interpretacao.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/06_analises_praticas_e_interpretacao.ipynb)

## Referências

- Hernán, M. A.; Robins, J. M. (2020). *Causal Inference: What If*. Chapman & Hall/CRC. [miguelhernan.org](https://miguelhernan.org/whatifbook)
- James, G.; Witten, D.; Hastie, T.; Tibshirani, R.; Taylor, J. (2023). *An Introduction to Statistical Learning: with Applications in Python*. Springer. [DOI](https://doi.org/10.1007/978-3-031-38747-0)
- The Turing Way Community. *The Turing Way: A handbook for reproducible, ethical and collaborative research*. Versão 1.2.3 (2025), versão arquivada: [DOI](https://doi.org/10.5281/zenodo.15213042). [Guia online](https://book.the-turing-way.org/reproducible-research/reproducible-research/) (acesso em 9 de dezembro de 2026).

[↑ Voltar ao topo](#wiki-top)
