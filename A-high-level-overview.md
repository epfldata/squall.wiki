# Introduction
Squall is an online query processing tool built on top of [Storm](https://github.com/nathanmarz/storm). Similar to how Hive provides SQL syntax on top of Hadoop for doing batch processing, Squall executes SQL queries on top of Storm for doing online processing. Squall translates an SQL query into a query plan consisting of a DAG of Relational Algebra operators. Each operator is implemented as a Storm component (Spout or Bolt), such that the query plan is executed as a Storm topology. 

### Query Optimizer
The basic processing unit is _component_. Each component contains multiple operators and executes in parallel on multiple nodes. Our cost-based query optimizer automatically assigns operators to components, specifies the connection between components, and assigns the parallelism for each component. 

The optimizer ensures efficient resource utilization and scalability. It aims to minimize latency and the number of machines used, and to maximize throughput. The key ideas are _Universal producer-consumer balance_ (the speed balance holds among any two communicating machines) and _Application-level batching_ (we programmatically set the batch sizes and we find a sweet spot between latency and throughput). The optimizer applies various optimizations on the query plan, which includes pushing down selections and projections. For convenience, we also provide versions of the optimizer in which a user can specify manually parallelism and/or join ordering.

Existing systems for low-latency (tens of milliseconds) distributed processing, such as Microsoft Naiad, do not have SQL interface nor assign components' parallelisms automatically. The latter turns out to be a big problem: a small parallelism leads to overloading machines, which hurts both latency and throughput. Whereas, a big parallelism keeps machines idle, which is very expensive in cloud computing environments.

[//]: # (In addition, Squall chains multiple operators on each node, such that the output of an operator is pipelined to the input of another, in a similar fashion to how Nephele/PACT [1] does for batch processing.)

### Operators
Internally, Squall contains the following Relational Algebra operators: Selection, Projection, Distinct, Aggregation and Join. All the operators works “on-the-fly”, as soon as a
tuple arrives it is processed. Distinct and Aggregation operators need to store a
state that is constantly updated. The Join operator supports arbitrary equi-joins and it
works as follows: tuples with the same key have to be processed within a single
node. Thus, it is guaranteed that the Join operator nodes will not have to communicate in order to produce the result. When a tuple arrives on a node, it is appended to the materialized state of the corresponding relation and joined with the that of the opposite relation. For equi-joins, it is quite efficient,
since materializations are stored as hash tables containing join condition value
as the key. This algorithm is essentially a version of Symmetric Hash Join SHJ [1]
executing simultaneously at multiple nodes. Our version of SHJ provides correct results for tuples seen so far (tuples which are fully propagated). This also permits extending the aggregation process to include evaluating approximate estimates with confidence bounds through sampling (e.g. Hash Ripple Join [2]).

In addition to SHJ, Squall includes an implementation of the Theta-Join algorithm presented in our paper "Scalable and Adaptive Online Joins" [3]. The main advantage of Theta-Join is that by design, it allows for arbitrary user defined join predicates and not only equi-joins. The tuples are randomly distributed among the nodes, while respecting a certain mapping that ensures consistency, correctness and completeness of the results. The Theta-Join implementation is also efficient when data value distributions are skewed. For example, a theta-join operator outperforms an equi-join operator under data skew as it balances the load over all nodes.

### Indexes
To reduce lookup time, Squall's implementation of Theta-Join uses indexes that are built on the fly, based on the join condition. For example: having two relations ```R(A,B,C)``` and ```S(C,D,E)``` and the following join condition:
```sql
R.C = S.C AND 3 * R.A < S.D
```
In such case, hash-indexes are created on ```R.C``` and ```S.C``` and B+Trees (or binary trees) indexes are created on ```R.A``` and ```S.D```. Each new arriving tuple is stored in the corresponding index for future lookup and the indexes are updated continuously.

### Out-of-Core
Squall is a hybrid main-memory/disk-based system, that is, it can operate out-of-core. The current back-end storage engine for out of core computation is [Berkeley DB](http://www.oracle.com/technetwork/database/database-technologies/berkeleydb/overview/index.html).

## References

[1] W. Hong and M. Stonebraker. Optimization of Parallel Query Execution Plans in XPRS. Distributed and Parallel Databases, 1(1):9–32, 1993.

[2] P. J. Haas and J. M. Hellerstein, “Ripple joins for online aggregation” in
Proceedings of the 1999 ACM SIGMOD international conference on Management of data, SIGMOD ’99, (New York, NY, USA), pp. 287–298, ACM, 1999.

[3] M. Elseidy, A. Elguindy and A. Vitorovic. ["Scalable and Adaptive Online Joins"](http://www.vldb.org/pvldb/vol7/p441-elseidy.pdf), in VLDB 2014.