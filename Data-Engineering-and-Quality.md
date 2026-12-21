<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Engenharia-e-Qualidade-de-Dados">Português</a></p>

*Can the published number be reconstructed?*

## Define the grain

A payment feed has one row per event. A monthly report has one row per customer and month. Between them, define which events count, how refunds are signed, which time zone closes the month and whether currencies can be aggregated. Record the source version and the transformation that produced each report.

## Turn assumptions into checks

A data contract should state what must hold, when to check it and what to do on failure. For a single-currency ledger, require a nonempty unique event ID, an integer amount in cents and an event time with an explicit offset. Reject missing join keys before matching and verify the expected cardinality.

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

Event 103 points to customer 9, absent from the register. The cardinality check detects duplicate customer keys. The indicator detects missing matches. A clean result still permits incorrect customer assignments, so reconcile a sample against source documents.

## Replay a late correction

Consider a separate batch delivered over three days. Late events arrive after the period they describe. In the ledger below, use IDs A and B for the charges, B again for the retry and C for the refund. Which entries change the balance?

Suppose two charges of 1,000 and 600 cents arrive on Monday. A retry repeats the second event on Tuesday and a separate refund of 200 cents arrives Wednesday. The net balance is 1,400 cents. Summing every delivery gives 2,000. Deduplicating by amount instead of ID would also discard legitimate equal purchases.

Replay the batch twice and compare keys, counts and totals. Quarantine conflicting payloads for the same ID. Track arrival time separately from event time so the report identifies which closed periods require revision.

Suppose instead that refund C occurred on the last day of a month and arrived on the second day of the next month. A report closed before its arrival shows 1,600 cents. Under an explicit event-time attribution policy that revises closed periods, the revised report shows 1,400 cents. Retain both versions, the ingestion cutoff and the reason for revision. Replaying C leaves the revised balance unchanged. Other closing policies may record the adjustment in a different period.

## Related articles

[Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases) · [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing) · [Machine Learning Operations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Machine-Learning-Operations)

## Study materials

- **Technical guide** · [02_etl_e_preparacao_de_dados.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/reference_materials/02_etl_e_preparacao_de_dados.pdf)
- **Practice notebook** · [02_etl_e_preparacao_de_dados.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/02_data_analysis_visualization/02_etl_e_preparacao_de_dados.ipynb)

## References

- pandas. [DataFrame joins and cardinality validation](https://pandas.pydata.org/docs/reference/api/pandas.merge.html)

[↑ Back to top](#wiki-top)
