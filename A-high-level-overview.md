# Introduction
Squall is an online distributed query engine that supports complex query processing and achieves high throughput and low latency. It puts together state-of-the-art partitioning schemes, local query operators, and techniques for scalable online query processing. Squall is built on top of [Storm](https://github.com/nathanmarz/storm). Similar to how Hive provides SQL syntax on top of Hadoop for doing batch processing, Squall executes SQL queries on top of Storm for doing online processing. Squall translates an SQL query into a query plan consisting of a DAG of Relational Algebra operators. More information on query optimization is available [here](https://github.com/epfldata/squall/wiki/Query-optimization). Each operator is implemented as a Storm component (Spout or Bolt), such that the query plan is executed as a Storm topology. In addition to SQL interface, Squall also provides Functional, [Interactive](https://github.com/epfldata/squall/wiki/Squall-REPL) and [Imperative](https://github.com/epfldata/squall/wiki/Imperative-Squall-interface) interface.

### What is unique about Squall?
**Skew-resilient join operators.** Existing open-source online systems provide distribution primitives (e.g., communication patterns over DAG of tasks, fault tolerance, elasticity etc.) and low-level performance optimizations (e.g., by using efficient communication libraries). Unfortunately, these systems provide only vanilla database operators, such as hash-based equi-joins (and general UDFs), which do not perform well in the case of skew. In contrast, Squall provides efficient join operators, that is, skew-resilient partitioning schemes and efficient local join operators. Each operator performs the best for a certain data distribution. We focus on operators with large state, with full-history or window semantics. Our operators scale very well (we tested it on clusters with up to 220 hardware threads).

**SQL interface with resource-aware query optimizer.** Squall provides a query optimizer that optimizes for latency, throughput and resource utilization. The optimizer decides on the optimal join order and the parallelism for each operator. This is very important, as an insufficient parallelism leads to overloading machines, which hurts both latency and throughput. Whereas, too big parallelism keeps machines idle, wasting the resources.

### Squall architecture
Squall architecture is illustrated below. An example query plan has selections (&sigma;), projections (&pi;), joins (&#8904;) and aggregations (Agg).

<img src="https://github.com/epfldata/squall/wiki/images/SquallArchitecture.png" width="850" />

### Components
The basic processing unit is _component_. Each component contains multiple operators and executes in parallel on multiple nodes. A component is defined by the partitioning scheme on its input, and the chain of (local) operators it executes.

### Operators
Internally, Squall contains the following operators: Selection, Projection, Distinct, Aggregation and Join. All the operators works “on-the-fly”, as soon as a
tuple arrives it is processed. Distinct and Aggregation operators need to store a
state that is constantly updated. The Join operator supports arbitrary equi-joins and it
works as follows: tuples with the same key have to be processed within a single
node. Thus, it is guaranteed that the Join operator nodes will not have to communicate in order to produce the result. When a tuple arrives on a node, it is appended to the materialized state of the corresponding relation and joined with the that of the opposite relation. For equi-joins, it is quite efficient,
since materializations are stored as hash tables containing join condition value
as the key. This algorithm is essentially a version of Symmetric Hash Join SHJ [1]
executing simultaneously at multiple nodes. Our version of SHJ provides correct results for tuples seen so far (tuples which are fully propagated). This also permits extending the aggregation process to include evaluating approximate estimates with confidence bounds through sampling (e.g. Hash Ripple Join [2]).

In addition to SHJ, Squall includes an implementation of the Theta-Join algorithm presented in our paper "Scalable and Adaptive Online Joins" [3]. The main advantage of Theta-Join is that by design, it allows for arbitrary user defined join predicates and not only equi-joins. The tuples are randomly distributed among the nodes, while respecting a certain mapping that ensures consistency, correctness and completeness of the results. The Theta-Join implementation is also efficient when data value distributions are skewed. For example, a theta-join operator outperforms an equi-join operator under data skew as it balances the load over all nodes. For more information on theta-joins, please visit [this page](https://github.com/epfldata/squall/wiki/Theta-Join-usage-&-implementation).

### Indexes
To reduce lookup time, Squall's implementation of Theta-Join uses indexes that are built on the fly, based on the join condition. For example: having two relations ```R(A,B,C)``` and ```S(C,D,E)``` and the following join condition:
```sql
R.C = S.C AND 3 * R.A < S.D
```
In such case, hash-indexes are created on ```R.C``` and ```S.C``` and B+Trees (or binary trees) indexes are created on ```R.A``` and ```S.D```. Each new arriving tuple is stored in the corresponding index for future lookup and the indexes are updated continuously.

## References

[1] W. Hong and M. Stonebraker. Optimization of Parallel Query Execution Plans in XPRS. Distributed and Parallel Databases, 1(1):9–32, 1993.

[2] P. J. Haas and J. M. Hellerstein, “Ripple joins for online aggregation” in
Proceedings of the 1999 ACM SIGMOD international conference on Management of data, SIGMOD ’99, (New York, NY, USA), pp. 287–298, ACM, 1999.

[3] M. Elseidy, A. Elguindy and A. Vitorovic. ["Scalable and Adaptive Online Joins"](http://www.vldb.org/pvldb/vol7/p441-elseidy.pdf), in VLDB 2014.