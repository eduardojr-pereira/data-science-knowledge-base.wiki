<a id="wiki-top"></a>

<div align="center">

# Relational and NoSQL Databases

*Data models, integrity and transactions*

</div>

---

### Data models and integrity

A relational database represents information through relations with attributes and tuples. Keys distinguish entities; foreign keys constrain references; functional dependencies express facts about how attributes determine others. Normalization separates facts with distinct dependencies to reduce redundancy and update anomalies. Third normal form and Boyce–Codd normal form use functional dependencies under different conditions; decomposition should preserve information through lossless joins, and dependency preservation is a separate property. Denormalization may help a measured workload but introduces explicit consistency obligations.

A query expresses operations such as selection, projection, joins and aggregation. SQL is often bag-based rather than purely set-based; NULL introduces three-valued logic. Counting rows differs from counting non-null values, and an outer join can introduce nulls. A query can run successfully while silently changing the unit of analysis through a one-to-many join. Cardinality and constraints should be checked as scientific data-quality controls.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Transactions and alternative models

ACID describes atomicity, consistency with invariants, isolation and durability. Isolation levels differ in the concurrent anomalies they prevent; serializability requires outcomes equivalent to some serial transaction order. Indexes trade write and storage overhead for access efficiency; query planners choose physical execution strategies based on available statistics and operators.

Key-value stores prioritize lookup by key; document stores represent nested records; graph stores make traversals explicit; wide-column models organize data by access patterns. NoSQL does not imply absence of schema, transactions or consistency. Choose based on access paths, constraints, concurrency and failure behavior, not on a universal hierarchy of database technologies. Distributed guarantees are treated in the article on distributed processing.

Atomicity means that a transaction takes effect as a whole or not at all. Consistency means that a correctly specified transaction preserves required invariants from a valid initial state. Isolation governs which effects of concurrent transactions can be observed, and durability means committed effects survive failures covered by the system guarantee. ACID does not guarantee that application logic expresses the correct scientific or business rules.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Worked example: join multiplication

A customer has two orders worth 40 and 60 units. The same customer has three support tickets. Joining orders and tickets by customer produces six rows: each order appears three times, so the naive sum is 300 instead of 100. Aggregate orders and tickets independently at customer level before joining when customer-level totals are the target. Verify both uniqueness and the conservation of meaningful totals. A DISTINCT over amount alone is not a general repair: different orders may have identical amounts.

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### Related articles

- [Computational Foundations and Programming](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computational-Foundations)
- [Data Analysis and Visualization](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Analysis-and-Visualization)
- [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>

---

### References

- Silberschatz, A.; Korth, H. F.; Sudarshan, S. *Database System Concepts*. 7th ed. [Source](https://www.db-book.com/index.html)
- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [Source](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)

<p align="right"><sub><a href="#wiki-top">↑ Back to top</a></sub></p>
