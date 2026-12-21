<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Big-Data-e-Processamento-Distribu%C3%ADdo">Português</a></p>

*Partitioning, aggregation and fault tolerance*

## Why distribute computation?

A distributed system coordinates computations and data across machines connected by a network. Large volume alone is not a sufficient reason to distribute: storage capacity, latency, throughput, memory, reliability and workload determine whether a single-machine solution is adequate. Parallel speedup is limited by serial work, scheduling overhead, communication and uneven partition sizes. A data skew can make one worker dominate total execution time.

Partitioning divides data or work; replication creates copies for availability, durability or locality. They solve different problems. Batch processing operates on bounded inputs; stream processing deals with ongoing events and requires explicit notions of event time, processing time, ordering and late arrivals. MapReduce-style computations transform partitions and combine grouped results; shuffles move data across workers, potentially dominating runtime. Associative and commutative aggregation, where appropriate, allows partial results to be combined; some aggregates need richer state than a single scalar.

## Failure and consistency

Idempotency means that processing the same event again leaves the same final state. Test it by replaying a payment with its original event ID and checking the balance.

Networks can delay, lose or partition communication; processes may fail independently. The CAP impossibility result concerns the simultaneous guarantees of atomic consistency (linearizability) and availability during network partitions in its specified model. It is not simply a permanent choice of any two marketing labels. Different operations and failure conditions can have different guarantees. Read consistency, transaction isolation and durability are distinct concepts.

Retries can repeat effects; idempotent writes, deduplication keys, checkpoints and transactional boundaries mitigate duplication under explicit assumptions. Exactly-once processing claims must identify the scope of the guarantee, including external sinks. A successful single-node simulation cannot establish distributed fault tolerance. Verify invariants under realistic failures, not merely aggregate throughput in a favorable benchmark.

An operation is idempotent with respect to a specified state or effect if repeating it with the same input has the same effect as applying it once. Setting a record to a fixed value can be idempotent for that record; incrementing its balance is not. The guarantee must include any side effects that matter, such as notifications or billing.

## Worked example: mergeable statistics

Partition A has sum 40 and count 2; partition B has sum 60 and count 6. The respective means are 20 and 10. The global mean is (40+60)/(2+6)=12.5, not their unweighted average 15. The partial state (sum,count) merges by component-wise addition. This operation is associative in exact arithmetic, although floating-point reduction order can affect numerical results. Medians cannot generally be merged from local medians alone; exact or approximate quantile algorithms need additional information.

## Find the slow partition

If one key represents 60% of the records, hashing by that key can leave one worker with most of the work. Inspect the largest partition and the median before adding workers. For sums, combine partial totals locally before the shuffle. An exact median cannot generally be recovered from local medians and counts alone.

Continue with [Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality).

## Related articles

- [Computational Foundations and Programming](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Computational-Foundations)
- [Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases)
- [Ethics, Privacy and Reproducibility](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Scientific-Responsibility)

## Study materials

- **Technical guide** · [11_etl_qualidade.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/10_big_data_distributed_processing/reference_materials/11_etl_qualidade.pdf)
- **Practice notebook** · [11_etl_qualidade.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/10_big_data_distributed_processing/11_etl_qualidade.ipynb)

## References

- Kleppmann, M. (2017). *Designing Data-Intensive Applications*. O’Reilly. [oreilly.com](https://www.oreilly.com/library/view/designing-data-intensive-applications/9781491903063/)
- Gilbert, S.; Lynch, N. (2002). Brewer’s conjecture and the feasibility of consistent, available, partition-tolerant web services. *SIGACT News*, 33(2). [DOI](https://doi.org/10.1145/564585.564601)

[↑ Back to top](#wiki-top)
