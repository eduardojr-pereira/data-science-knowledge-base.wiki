<a id="wiki-top"></a>

<p align="right"><a href="https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Fundamentos-Computacionais-e-Programa%C3%A7%C3%A3o">Português</a></p>

*Algorithms, abstractions and numerical reliability*

## Data structures and contracts

Programming turns a conceptual algorithm into operations with defined inputs, outputs and invariants. Sequences preserve order; sets represent membership; mappings associate keys with values; graphs represent relationships. A data structure should reflect the required operations, not the popularity of a library. Mutability and aliasing matter: two references to the same mutable object may expose changes across apparently separate computations. An invariant is a property that remains true at specified points of an algorithm, such as before and after each loop iteration. A function with an explicit contract makes assumptions testable and reduces hidden state.

Numerical precision matters when small increments disappear next to a large running total. Compare sums computed in opposite orders.

A numerical algorithm additionally depends on finite precision, overflow, underflow and accumulation of rounding error. Floating-point equality is not a universal substitute for a tolerance appropriate to the quantity and its scale. Integer arithmetic is exact only within its represented range. An algorithm's mathematical correctness and an implementation's numerical reliability are distinct claims.

## Complexity and verification

Asymptotic complexity and testing answer different questions. How does the number of operations grow, and which inputs expose an incorrect result?

Asymptotic notation describes growth as input size increases. A linear scan is O(n); binary search in a sorted random-access sequence is O(log n); sorting by comparisons generally needs Ω(n log n) comparisons in the worst case. These bounds describe a computational model, not wall-clock time. Memory allocation, locality and input distribution can dominate real performance. Hash-table lookup may have expected constant time under suitable hashing assumptions, but this is not a universal worst-case guarantee.

Test a function against empty, singleton, duplicated, boundary and malformed inputs; also test an invariant on many valid inputs. Tests provide evidence about the specified cases, not proof of absence of defects. A total-correctness proof can establish that the preconditions initialize the invariant, every iteration preserves it, the invariant and exit condition imply the desired postcondition, and the algorithm terminates.

## Worked example: aggregation

To compute a mean in one pass, maintain a sum and count, updating both for each valid value. For the sequence 2, 4, 9 the final state is (15,3), so the mean is 5. The invariant is that the sum and count equal those of the processed prefix. The algorithm takes O(n) operations and O(1) auxiliary storage under a fixed-width arithmetic model. An empty input must be handled explicitly; a mean of no observations is undefined. For floating-point inputs, summation order and error accumulation deserve attention.

## A test for a streaming mean

Process 2, a missing value and 8 together. Now split the stream just before 8 and combine the two partial states. Both runs should give 5. Try a harder case with batches [2, 4] and [9]. Averaging the two batch means gives 6. If you keep only the mean, how can you tell how many observations each batch represents? Combine the states (6, 2) and (9, 1) by adding sums and counts: (15, 3). The global mean is 5, not 6.

Continue with [Data Engineering and Quality](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Data-Engineering-and-Quality).

## Related articles

- [Mathematical Foundations](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Mathematical-Foundations)
- [Relational and NoSQL Databases](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Databases)
- [Big Data and Distributed Processing](https://github.com/eduardojr-pereira/data-science-knowledge-base/wiki/Distributed-Processing)

## Study materials

- **Technical guide** · [06_pandas.pdf](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/01_python_programming/reference_materials/06_pandas.pdf)
- **Practice notebook** · [05_pandas.ipynb](https://github.com/eduardojr-pereira/data-science-knowledge-base/blob/main/01_python_programming/05_pandas.ipynb)

## References

- Cormen, T. H.; Leiserson, C. E.; Rivest, R. L.; Stein, C. (2022). *Introduction to Algorithms*. 4th ed. MIT Press. [mitpress.mit.edu](https://mitpress.mit.edu/9780262046305/introduction-to-algorithms/)
- ACM Data Science Task Force (2021). *Computing Competencies for Undergraduate Data Science Curricula*. [DOI](https://doi.org/10.1145/3453538)

[↑ Back to top](#wiki-top)
