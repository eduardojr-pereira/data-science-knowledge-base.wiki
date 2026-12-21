<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing">English</a></p>

*Particionamento, agregação e tolerância a falhas*

## Por que distribuir a computação?

Um sistema distribuído coordena computações e dados entre máquinas conectadas por rede. Volume elevado isoladamente não é razão suficiente para distribuir: capacidade de armazenamento, latência, vazão, memória, confiabilidade e carga de trabalho determinam se uma máquina é suficiente. O ganho de velocidade paralelo é limitado por trabalho serial, agendamento, comunicação e tamanhos desiguais de partições. O desbalanceamento pode fazer um trabalhador dominar o tempo total de execução.

O particionamento divide dados ou trabalho; a replicação cria cópias para disponibilidade, durabilidade ou localidade. Resolvem problemas distintos. O processamento em lote opera sobre entradas limitadas; o processamento de fluxos lida com eventos contínuos e exige noções explícitas de tempo do evento, tempo de processamento, ordenação e chegadas tardias. Computações do tipo MapReduce transformam partições e combinam resultados agrupados; shuffles movem dados entre trabalhadores e podem dominar o tempo de execução. Agregação associativa e comutativa, quando adequada, permite combinar resultados parciais; alguns agregados exigem estado mais rico que um escalar.

## Falhas e consistência

Idempotência significa que reprocessar o mesmo evento preserva o estado final. Teste essa propriedade reenviando um pagamento com o ID original e conferindo o saldo.

Redes podem atrasar, perder ou particionar comunicações; processos podem falhar independentemente. O resultado de impossibilidade CAP trata das garantias simultâneas de consistência atômica (linearizabilidade) e disponibilidade durante partições de rede no modelo especificado. Não é simplesmente escolha permanente de quaisquer dois rótulos comerciais. Operações e condições de falha distintas podem ter garantias diferentes. Consistência de leitura, isolamento transacional e durabilidade são conceitos distintos.

Retentativas podem repetir efeitos; escritas idempotentes, chaves de deduplicação, checkpoints e fronteiras transacionais mitigam duplicação sob hipóteses explícitas. Afirmações de processamento exatamente uma vez devem identificar o escopo da garantia, incluindo destinos externos. Uma simulação bem-sucedida em um nó não estabelece tolerância a falhas distribuídas. Verifique invariantes sob falhas realistas, não apenas vazão agregada em benchmark favorável.

Uma operação é idempotente em relação a um estado ou efeito especificado se repeti-la com a mesma entrada produz o mesmo efeito que aplicá-la uma única vez. Atribuir um valor fixo a um registro pode ser idempotente para esse registro; incrementar seu saldo não é. A garantia deve abranger os efeitos colaterais relevantes, como notificações ou cobranças.

## Exemplo resolvido: estatísticas combináveis

A partição A tem soma 40 e contagem 2; a partição B tem soma 60 e contagem 6. As médias respectivas são 20 e 10. A média global é (40+60)/(2+6)=12,5, não sua média não ponderada 15. O estado parcial (soma,contagem) se combina por adição componente a componente. Essa operação é associativa em aritmética exata, embora a ordem de redução em ponto flutuante possa afetar resultados numéricos. Medianas não podem, em geral, ser combinadas apenas a partir das medianas locais; algoritmos de quantis exatos ou aproximados exigem informação adicional.

## Localize a partição lenta

Se uma chave concentra 60% dos registros, particionar pelo hash dessa chave pode deixar a maior parte do trabalho com um único executor. Compare a maior partição com a mediana antes de adicionar executores. Para somas, combine totais parciais localmente antes da redistribuição. Em geral, medianas e contagens locais não bastam para recuperar a mediana exata.

Continue em [Engenharia e Qualidade de Dados](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Engenharia-e-Qualidade-de-Dados).

## Artigos relacionados

- [Fundamentos Computacionais e Programação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Computacionais-e-Programa%C3%A7%C3%A3o)
- [Bancos de Dados Relacionais e NoSQL](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Bancos-de-Dados-Relacionais-e-NoSQL)
- [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/%C3%89tica%2C-Privacidade-e-Reprodutibilidade)

## Materiais de estudo

- **Guia técnico** · [11_etl_qualidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/10_big_data_distributed_processing/reference_materials/11_etl_qualidade.pdf)
- **Notebook prático** · [11_etl_qualidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/10_big_data_distributed_processing/11_etl_qualidade.ipynb)

## Referências

- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [oreilly.com](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)
- Gilbert, S.; Lynch, N. (2002). Brewer’s conjecture and the feasibility of consistent, available, partition-tolerant web services. *SIGACT News*, 33(2). [DOI](https://doi.org/10.1145/564585.564601)

[↑ Voltar ao topo](#wiki-top)
