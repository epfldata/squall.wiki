### Nested queries

Third, for long time nested queries was performed by blocking (no online implementation found in literature) and by using a nested loop join (in batch processing). Here, we show how nested queries can efficiently be supported in online processing by coupling a hash join and by revoking inaccurate results. Still, we manually transform correlated nested queries into flat plans (if possible). 

SUM cannot without Online aggregation
MAX can be pipelined (hope that data is not sorted)
AVG cannot be on more nodes without batching

Currently, Squall does not support nested queries. Actually, supporting nested queries in online fashion will incur many deletions of the previously produced tuples. Thus, a solution would be to batch tuples at the output of the nested part of the query for certain amount of time (configurable), in order to decrease network traffic incurred by sending/deleting the same tuple.

### Approximation techniques
Very useful when nested query has SUM. Why we are not doing approximation - what if we don't have full file ahead. How to learn about statistics when we spread around many input nodes? How to make processed data representative? And still preserve locality? 20\% of data processed doesn't mean 20\% of the result. Not just statistics, but also join intermediate size.

### Data stream processing
Data arrives in streaming fashion; the state of the system is part of the recently seen data (say, a sliding or tumbling window over the stream), and we do queries over the stream using window semantics. A similar system: Esper(streaming SQL over storm) https://github.com/nathanmarz/storm/wiki/DSLs-and-multilang-adapters. More information: J Kang, J F Naughton, S D Viglas: Evaluating Window Joins over Unbounded Streams, ICDE 2003.

### Different Join Strategies
This includes implementing two join strategies: 
* **A broadcast join.** If we have join between two relations, out of which one is very small, it might be better if we broadcast the smaller relation across all the nodes performing the join. For a small period of time while the smaller relation is broadcasted we will produce no result tuples, but afterwards we will not be constrained by the number of different join keys in the smaller relation. In addition we can uniformly partition load from the bigger relation to a set of nodes performing join, regardless of the join keys. Relevant papers: Early hash join: a configurable algorithm for the efficient and early production of join results, R. Lawrence, VLDB 05.
* **Merge join.** If tuples arrive in the sorted order from both relations we will join, we can perform merge-join in online fashion. For example, this is satisfied for LINEITEM and ORDERS relations from TPC-H. When you join all the tuples with some key `x`, you can safely delete all the tuples from the both relations with the key less than `x`. Thus, merge join requires much less space than a hash-based join. However, we have to be careful when parallelizing the operator over multiple nodes, such that the tuples with the same join key still goes to the same node.
* Star joins. We can implement a multi-way star join within a single component!

### Combine batch and online processing
* Batch processing might require less space/number of nodes used.
* Batch processing might save some network traffic (for example, due to pre-aggregations)

### Failure-resistance
Currently, if a tuple fails, whole topology has to be restarted. Transactional spouts along with Kafka might solve offers transactional properties, which are necessary for exactly-once logic. More information can be found [here](https://groups.google.com/forum/?fromgroups#!topic/storm-user/BId3hZrpX8w).

### Broad ideas
* Optimize for different HW.
* Support analytics operators outside SQL, i.e. for data mining.