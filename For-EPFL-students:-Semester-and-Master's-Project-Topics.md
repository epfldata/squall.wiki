### Click-stream and funnel analytics
The idea is to express click-stream and funnel analytics in SQL and run in it Squall to boost productivity. 
Related papers:
* YSmart: Yet Another SQL-to-MapReduce Translator, ICDCS 2011, by Facebook
* The Unified Logging Infrastructure for Data Analytics at Twitter, VLDB 2012

For more details, please contact us.

### Run Squall on a real dataset, and compare the join implementations
E.g. Sloan Digital Sky Survey (SDSS). Data is available at http://www.sdss3.org/dr10/data_access/. It was mentioned as reference [19] in [A Non-blocking Parallel Spatial Join Algorithm, ICDE 2002](http://pages.cs.wisc.edu/~gangluo/spatialjoin.pdf).

### Fault Tolerance
Currently, if a tuple fails, whole topology has to be restarted. Storm offers some fault-tolerance primitives to guarantee exactly-once semantics, but it is extremely inefficient, because it is transaction-based. More information can be found [here](https://groups.google.com/forum/?fromgroups#!topic/storm-user/BId3hZrpX8w).

The solution which fits better is from FTOpt [1]. This paper defines a protocol which guarantees exactly-once semantics, and it works with multiple fault-tolerance strategies. The goal of this project is to implement the protocol and several fault-tolerance strategies:
* rollback recovery (upstream backup, materializing state/output or diskless checkpointing) as described in FTOpt [1],
* active replication, akin to Borealis-R [3], Borealis [4], Flux [5],
* parallel recovery, akin to [6] and RAMCloud [7].
* this paper is not about fault-tolerance, but it can be turned out in a very scalable one [8]

### Incremental processing for iterative algorithms
Previously, Google implemented PageRank algorithm in MapReduce. This induced huge latencies in showing recent changes in web in Google Search. Nowadays, Google uses [Colossus](http://www.wired.com/wiredenterprise/2012/07/google-colossus/) for incremental processing of PageRank. Google Colossus is not open-source.

### Different Join Strategies
This includes implementing several join strategies: 
* **Latency/resource utilization tradeoff.** An extreme case is a broadcast join. If one relation is very small and can fit in memory, it makes sense to broadcast it across all the nodes performing the join. For a small period of time while the smaller relation is broadcasted the join will produce no result tuples, but it pays off in saving storage. Namely, no tuples from the bigger relation need to be saved. Similarly to "Processing Theta-Join using MapReduce" [2], we can uniformly partition load from the bigger relation to a set of nodes performing join, regardless of the join keys. The idea can be generalized for combining short-term tuple aggregation with tuple join phases. Relevant papers: Early hash join: a configurable algorithm for the efficient and early production of join results, R. Lawrence, VLDB 05.
* **Merge join.** If tuples arrive in the sorted order from both relations we will join, we can perform merge-join in an online fashion. For example, this is satisfied for LINEITEM and ORDERS relations from TPC-H. When you join all the tuples with some key `x`, you can safely delete all the tuples from the both relations with the key less than `x`. Thus, merge join requires much less space than a hash-based join. However, we have to be careful when parallelizing the operator over multiple nodes, such that the tuples with the same join key still go to the same node.
* **Star joins.** A multi-way star join can be implemented within a single component by using referential partitioning. For example, CUSTOMER-ORDERS-LINEITEM join from TPC-H schema consists of two joins CUSTOMER-ORDERS, and ORDERS-LINEITEM, both having 1:n relationship. The only requirement is that there is a way (or component) which knows which orderkey belongs to which custkey.
* **Disk-based joins.** More information: 
     * RPJ: producing fast join results on streams through rate-based optimization, SIGMOD, 2005.
     * Hash-Merge Join: A Non-blocking Join Algorithm for Producing Fast and Early Join Results, ICDE, 2004.

### Data stream processing
Data arrives in streaming fashion; the state of the system is part of the recently seen data (say, a sliding or tumbling window over the stream), and we do queries over the stream using window semantics. A similar system: [Esper](https://github.com/nathanmarz/storm/wiki/DSLs-and-multilang-adapters)(streaming SQL over storm). More information: 
* J Kang, J F Naughton, S D Viglas: Evaluating Window Joins over Unbounded Streams, ICDE 2003.
* A Das, J Gehrke, M Riedewald: Approximate Join Processing over Data Streams, SIGMOD 2003.

### Sharing computation on nodes
We don't need to assign a separate node for different processing over the same tuple set. For example, we might have the a query addressing a single relation multiple times (for example, by using aliases), and applying different operators over it. We can use a single node to perform all the necessary processing for all a relation. This can be implemented by attaching multiple independent operator chains on a single component. A self-join is an interesting use-case. Sharing is possible on any component, not only on data sources. The system could support executing multiple queries at the same time by sharing as many components as possible. Relevant papers: QPipe: A simultaneously pipelined relational query engine, SIGMOD 2005, SharedDB: Killing One Thousand Queries With One Stone, VLDB 2012, Performance Prediction for Concurrent Database Workloads, SIGMOD 2011 and How to price shared optimizations in the cloud, VLDB 2012.

### Approximation techniques
There is a large, conceptually static database or data warehouse and we want to evaluate a query on it and see a continuously improving approximation of the query result, ideally with error bounds, while the computation of the query result is executing. Typically, the data would be read out of the database and fed into the Storm topology in random order to allow us to compute error bounds using statistical machinery. This can be done by randomly reshuffling database entries within a file _before_ starting the Storm topology. In that case, a scan at query processing time will be very efficient. However, for large databases, the reshuffling time might be unacceptable high, so a solution might be to do sampling in an online fashion. To be able to take representative samples, distinct parts of a file has to be accessed. On the other hand, a disk access per tuple would be very expensive. The fact that a single database file could be read in parallel aggravates the problem further. Relevant papers: Continuous sampling for online aggregation over multiple queries, SIGMOD 2010.

### Combine batch and online processing
* Batch tuple processing/sending saves network traffic.
* Amenable for nested queries.
* Combined with preaggregation, it reduces the size of data structures, and possibly the total number of nodes in a topology.

### Broad ideas
Support analytics operators outside SQL, i.e. for data mining or machine learning. Related papers/systems: 
* J. Lin, A. Kolcz, "Large-scale machine learning at twitter", SIGMOD 2012
* J. Cohen, B. Dolan, M. Dunlap, J. Hellerstein, C. Welton, "MAD skills: new analysis practices for big data", VLDB 2009.
* C. Engle, A. Lupher, R. Xin, M. Zaharia, M. Franklin, S. Shenker, I. Stoica, "Shark: Fast Data Analysis Using Coarse-grained Distributed Memory", SIGMOD 2012.
* [Apache Mahout](http://mahout.apache.org/). Scalable data mining and machine learning.
* [MOA Massive Online Analysis](http://moa.cms.waikato.ac.nz/). Real Time Analytics for Data Streams.
* [The R project](http://www.r-project.org) for statistical computing.

## References
[1] P. Upadhyaya, Y. Kwon and M. Balazinska "A Latency and Fault-Tolerance Optimizer for Online Parallel Query Plans", SIGMOD 2011

[2] A. Okcan and M. Riedewald, [Processing Theta-Joins using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf)

[3] J. Hwang, S. Cha, U. Cetintemel, S. Zdonik, "Borealis-R: A Replication-Transparent Stream Processing System for Wide-Area Monitoring Applications", SIGMOD 2008

[4] M. Balazinska, H. Balakrishnan, S. Madden, M. Stonebraker, "Fault-tolerance in the Borealis Distributed Stream Processing System", SIGMOD 2005

[5] M. Shah, J. Hellerstein, E. Brewer: "Highly Available, Fault-Tolerant, Parallel Dataflows", SIGMOD 2004

[6] J. Hwang, Y. Xing, U. Cetintemel, S. Zdonik, "A cooperative, Self-Configuring High Availability Solution for Stream Processing", ICDE 2007

[7] D. Ongaro, S. Rumble, R. Stutsman, J. Ousterhout, M. Rosenblum, "Fast Crash Recovery in RAMCloud", SOSP 2011

[8] J. Li, K. Tufte, V. Shkapenyuk, V. Papadimos, T. Johnson, D. Maier. Out-of-Order Processing: A New Architecture for High-Performance Stream Systems, VLDB 2008
