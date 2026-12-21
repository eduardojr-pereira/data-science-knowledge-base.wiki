<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Bancos-de-Dados-Relacionais-e-NoSQL">Português</a></p>

*Data models, integrity and transactions*

## Data models and integrity

A relational database represents information through relations with attributes and tuples. Keys distinguish entities; foreign keys constrain references; functional dependencies express facts about how attributes determine others. Normalization separates facts with distinct dependencies to reduce redundancy and update anomalies. Third normal form and Boyce–Codd normal form use functional dependencies under different conditions; decomposition should preserve information through lossless joins, and dependency preservation is a separate property. Denormalization may help a measured workload but introduces explicit consistency obligations.

A query expresses operations such as selection, projection, joins and aggregation. SQL is often bag-based rather than purely set-based; NULL introduces three-valued logic. Counting rows differs from counting non-null values, and an outer join can introduce nulls. A query can run successfully while silently changing the unit of analysis through a one-to-many join. Cardinality and constraints should be checked as scientific data-quality controls.

## Transactions and alternative models

ACID describes atomicity, consistency with invariants, isolation and durability. Isolation levels differ in the concurrent anomalies they prevent; serializability requires outcomes equivalent to some serial transaction order. Indexes trade write and storage overhead for access efficiency; query planners choose physical execution strategies based on available statistics and operators.

Atomicity means that a transaction takes effect as a whole or not at all. Consistency means that a correctly specified transaction preserves required invariants from a valid initial state. Isolation governs which effects of concurrent transactions can be observed, and durability means committed effects survive failures covered by the system guarantee. ACID does not guarantee that application logic expresses the correct scientific or business rules.

Key-value stores prioritize lookup by key; document stores represent nested records; graph stores make traversals explicit; wide-column models organize data by access patterns. NoSQL does not imply absence of schema, transactions or consistency. Choose based on access paths, constraints, concurrency and failure behavior, not on a universal hierarchy of database technologies. Distributed guarantees are treated in the article on distributed processing.

## Worked example: join multiplication

A customer has two orders worth 40 and 60 units. The same customer has three support tickets. Joining orders and tickets by customer produces six rows: each order appears three times, so the naive sum is 300 instead of 100. Aggregate orders and tickets independently at customer level before joining when customer-level totals are the target. Verify both uniqueness and the conservation of meaningful totals. A DISTINCT over amount alone is not a general repair: different orders may have identical amounts. If both distinct orders are worth 50, the naive sum is still 300, but SUM(DISTINCT amount) gives 50 rather than the correct 100.

## Check an access path

Consider orders filtered by customer and sorted by date. A composite index on customer and date may support both operations. Compare execution plans with representative data and check how many rows are read. A query covering almost the entire table may favor a scan. Account for index storage and write costs before retaining it.

Continue with [Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality).

## Related articles

- [Computational Foundations and Programming](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computational-Foundations)
- [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization)
- [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing)

## Study materials

- **Technical guide** · [03_sql_fundamentos_consultas.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/04_relational_nosql_databases/reference_materials/03_sql_fundamentos_consultas.pdf)
- **Practice notebook** · [03_sql_fundamentos_consultas.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/04_relational_nosql_databases/03_sql_fundamentos_consultas.ipynb)

## References

- Silberschatz, A.; Korth, H. F.; Sudarshan, S. *Database System Concepts*. 7th ed. [db-book.com](https://www.db-book.com/index.html)
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [oreilly.com](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

[↑ Back to top](#wiki-top)
