<a id="wiki-top"></a>

<div align="center">

# Big Data e Processamento Distribuído

*Particionamento, agregação e tolerância a falhas*

</div>

---

### Por que distribuir a computação?

Um sistema distribuído coordena computações e dados entre máquinas conectadas por rede. Volume elevado isoladamente não é razão suficiente para distribuir: capacidade de armazenamento, latência, vazão, memória, confiabilidade e carga de trabalho determinam se uma máquina é suficiente. O ganho de velocidade paralelo é limitado por trabalho serial, agendamento, comunicação e tamanhos desiguais de partições. O desbalanceamento pode fazer um trabalhador dominar o tempo total de execução.

O particionamento divide dados ou trabalho; a replicação cria cópias para disponibilidade, durabilidade ou localidade. Resolvem problemas distintos. O processamento em lote opera sobre entradas limitadas; o processamento de fluxos lida com eventos contínuos e exige noções explícitas de tempo do evento, tempo de processamento, ordenação e chegadas tardias. Computações do tipo MapReduce transformam partições e combinam resultados agrupados; shuffles movem dados entre trabalhadores e podem dominar o tempo de execução. Agregação associativa e comutativa, quando adequada, permite combinar resultados parciais; alguns agregados exigem estado mais rico que um escalar.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Falhas e consistência

Redes podem atrasar, perder ou particionar comunicações; processos podem falhar independentemente. O resultado de impossibilidade CAP trata das garantias simultâneas de consistência atômica (linearizabilidade) e disponibilidade durante partições de rede no modelo especificado. Não é simplesmente escolha permanente de quaisquer dois rótulos comerciais. Operações e condições de falha distintas podem ter garantias diferentes. Consistência de leitura, isolamento transacional e durabilidade são conceitos distintos.

Retentativas podem repetir efeitos; escritas idempotentes, chaves de deduplicação, checkpoints e fronteiras transacionais mitigam duplicação sob hipóteses explícitas. Afirmações de processamento exatamente uma vez devem identificar o escopo da garantia, incluindo destinos externos. Uma simulação bem-sucedida em um nó não estabelece tolerância a falhas distribuídas. Verifique invariantes sob falhas realistas, não apenas vazão agregada em benchmark favorável.

Uma operação é idempotente em relação a um estado ou efeito especificado se repeti-la com a mesma entrada produz o mesmo efeito que aplicá-la uma única vez. Atribuir um valor fixo a um registro pode ser idempotente para esse registro; incrementar seu saldo não é. A garantia deve abranger os efeitos colaterais relevantes, como notificações ou cobranças.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Exemplo resolvido: estatísticas combináveis

A partição A tem soma 40 e contagem 2; a partição B tem soma 60 e contagem 6. As médias respectivas são 20 e 10. A média global é (40+60)/(2+6)=12,5, não sua média não ponderada 15. O estado parcial (soma,contagem) se combina por adição componente a componente. Essa operação é associativa em aritmética exata, embora a ordem de redução em ponto flutuante possa afetar resultados numéricos. Medianas não podem, em geral, ser combinadas apenas a partir das medianas locais; algoritmos de quantis exatos ou aproximados exigem informação adicional.

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Artigos relacionados

- [Fundamentos Computacionais e Programação](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Computational-Foundations-pt-BR)
- [Bancos de Dados Relacionais e NoSQL](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Databases-pt-BR)
- [Ética, Privacidade e Reprodutibilidade](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/pt-BR/Scientific-Responsibility-pt-BR)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>

---

### Referências

- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [Fonte](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)
- Gilbert, S.; Lynch, N. (2002). Brewer’s conjecture and the feasibility of consistent, available, partition-tolerant web services. *SIGACT News*, 33(2). [Fonte](https://doi.org/10.1145/564585.564601)

<p align="right"><sub><a href="#wiki-top">↑ Voltar ao topo</a></sub></p>
