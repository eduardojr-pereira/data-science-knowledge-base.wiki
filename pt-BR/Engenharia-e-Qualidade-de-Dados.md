<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality">English</a></p>

*É possível reconstruir o número publicado?*

## Defina a granularidade

Um fluxo de pagamentos tem uma linha por evento. Um relatório mensal tem uma linha por cliente e mês. Entre ambos, defina quais eventos entram, o sinal dos estornos, o fuso do fechamento e se as moedas podem ser agregadas. Registre a versão da origem e a transformação que produziu cada relatório.

## Transforme hipóteses em verificações

Um contrato de dados deve explicitar a regra, o momento da verificação e a ação em caso de falha. Em um livro contábil com uma única moeda, exija um identificador de evento único e preenchido, valor inteiro em centavos e horário com deslocamento de fuso explícito. Rejeite chaves ausentes antes da junção e confira a cardinalidade esperada.

```python
import pandas as pd

events = pd.DataFrame({"event_id": [101, 102, 103], "customer_id": [7, 7, 9]})
customers = pd.DataFrame({"customer_id": [7, 8]})

if events["customer_id"].isna().any() or customers["customer_id"].isna().any():
    raise ValueError("Missing customer_id")

joined = events.merge(
    customers, on="customer_id", how="left", validate="many_to_one", indicator=True
)
unmatched = joined.loc[joined["_merge"] == "left_only", "event_id"]
print(unmatched.tolist())  # [103]
```

O evento 103 aponta para o cliente 9, ausente do cadastro. A verificação de cardinalidade detecta chaves duplicadas no cadastro. O indicador revela eventos sem correspondência. Mesmo com ambos os testes aprovados, um evento pode estar associado ao cliente errado. Confira uma amostra nos documentos de origem.

## Reprocesse uma correção tardia

Considere agora outro lote, entregue ao longo de três dias. Eventos tardios chegam após o período a que se referem. No exemplo a seguir, use os IDs A e B para as cobranças, B novamente para o reenvio e C para o estorno. Quais registros alteram o saldo?

Na segunda chegam cobranças de 1.000 e 600 centavos. Na terça uma tentativa de reenvio repete o segundo evento. Na quarta chega um estorno distinto de 200 centavos. O saldo líquido é 1.400 centavos. Somar todas as entregas produz 2.000. Deduplicar por valor em vez de identificador também descartaria compras legítimas de mesmo valor.

Processe o lote duas vezes e compare chaves, contagens e totais. Isole conteúdos conflitantes para o mesmo identificador. Registre a chegada separadamente da ocorrência para identificar os períodos fechados que precisam de revisão.

Suponha, em vez disso, que o estorno C tenha ocorrido no último dia de um mês e chegado no segundo dia do mês seguinte. Um relatório fechado antes de sua chegada mostra 1.600 centavos. Sob uma política explícita de atribuição pela data de ocorrência que revisa períodos fechados, o relatório revisado mostra 1.400 centavos. Preserve as duas versões, o corte de ingestão e o motivo da revisão. Reprocessar C mantém o saldo revisado. Outras políticas de fechamento podem registrar o ajuste em outro período.

## Artigos relacionados

[Bancos de Dados Relacionais e NoSQL](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Bancos-de-Dados-Relacionais-e-NoSQL) · [Big Data e Processamento Distribuído](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Big-Data-e-Processamento-Distribu%C3%ADdo) · [Operações de Machine Learning](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Opera%C3%A7%C3%B5es-de-Machine-Learning)

## Materiais de estudo

- **Guia técnico** · [02_etl_e_preparacao_de_dados.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/02_etl_e_preparacao_de_dados.pdf)
- **Notebook prático** · [02_etl_e_preparacao_de_dados.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/02_etl_e_preparacao_de_dados.ipynb)

## Referências

- pandas. [DataFrame joins and cardinality validation](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)

[↑ Voltar ao topo](#wiki-top)
