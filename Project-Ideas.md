For EPFL students: These ideas are also available as master projects.

### Nested queries

It is very hard to support nested queries in online context efficiently without approximation techniques. Assume we have a query

    SELECT SUM(R.A * S.C)
    WHERE R.A > (SELECT SUM(S.B) FROM S)

and that we do not perform flattening. Each time we process a new tuple from S, the result of the nested query will change, and we will also need to update the final result, either by adding some more tuples to the final aggregation, or by revoking some previously sent tuples.

Approximation techniques cannot completely solve the problem, but can drastically reduce the network traffic if an accurate prediction of the result for the nested query can be obtained really fast.

### Approximation techniques
There is a large, conceptually static database or data warehouse and we want to evaluate a query on it and see a continuously improving approximation of the query result, ideally with error bounds, while the computation of the query result is executing. Typically, the data would be read out of the database and fed into the Storm topology in random order to allow us to compute error bounds using statistical machinery. This can be done by randomly reshuffling database entries within a file _before_ starting the Storm topology. In that case, a scan at query processing time will be very efficient. However, for large databases, the reshuffling time might be unacceptable high, so a solution might be to do sampling in an online fashion. To be able to take representative samples, distinct parts of a file has to be accessed. On the other hand, a disk access per tuple would be very expensive. The fact that a single database file could be read in parallel aggravates the problem further.

### Data stream processing
Data arrives in streaming fashion; the state of the system is part of the recently seen data (say, a sliding or tumbling window over the stream), and we do queries over the stream using window semantics. A similar system: Esper(streaming SQL over storm) https://github.com/nathanmarz/storm/wiki/DSLs-and-multilang-adapters. More information: J Kang, J F Naughton, S D Viglas: Evaluating Window Joins over Unbounded Streams, ICDE 2003.

### Different Join Strategies
This includes implementing two join strategies: 
* **A broadcast join.** If we have join between two relations, out of which one is very small, it might be better if we broadcast the smaller relation across all the nodes performing the join. For a small period of time while the smaller relation is broadcasted we will produce no result tuples, but afterwards we will not be constrained by the number of different join keys in the smaller relation. In addition we can uniformly partition load from the bigger relation to a set of nodes performing join, regardless of the join keys. Can be combined with preaggregation for additional time/space benefits. Relevant papers: Early hash join: a configurable algorithm for the efficient and early production of join results, R. Lawrence, VLDB 05.
* **Merge join.** If tuples arrive in the sorted order from both relations we will join, we can perform merge-join in online fashion. For example, this is satisfied for LINEITEM and ORDERS relations from TPC-H. When you join all the tuples with some key `x`, you can safely delete all the tuples from the both relations with the key less than `x`. Thus, merge join requires much less space than a hash-based join. However, we have to be careful when parallelizing the operator over multiple nodes, such that the tuples with the same join key still goes to the same node.
* **Star joins.** We can implement a multi-way star join within a single component!

### Sharing computation on nodes
We don't need to assign a new node for different processing over the same tuple set. For example, we might have the a query addressing a single relation multiple times (by using aliases). We can use a single node to perform processing necessary for all the relation addressing. This can be implemented by attaching multiple independent operator chains on a single component. A self-join is an interesting use-case.

Sharing is possible on any component, not only on data sources. The system could support executing multiple queries at the same time by sharing as many as possible components.  

Relevant papers: ``QPipe: A simultaneously pipelined relational query engine``, ``SharedDB: Killing One Thousand Queries With One Stone'', VLDB 2012, ``Performance Prediction for Concurrent Database Workloads'', SIGMOD 2011.

### Failure-resistance
Currently, if a tuple fails, whole topology has to be restarted. Transactional spouts along with Kafka might solve offers transactional properties, which are necessary for exactly-once logic. More information can be found [here](https://groups.google.com/forum/?fromgroups#!topic/storm-user/BId3hZrpX8w).

### Combine batch and online processing
* Batch tuple processing/sending saves network traffic.
* Amenable for nested queries.
* Combined with preaggregation, it reduces the size of data structures, and possibly total number of nodes in a topology.

### Broad ideas
* Support analytics operators outside SQL, i.e. for data mining or machine learning.