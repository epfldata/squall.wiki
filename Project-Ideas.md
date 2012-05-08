analytics

Third, for long time nested queries was performed by blocking (no online implementation found in literature) and by using a nested loop join (in batch processing). Here, we show how nested queries can efficiently be supported in online processing by coupling a hash join and by revoking inaccurate results. Still, we manually transform correlated nested queries into flat plans (if possible). 

Nested queries:
SUM cannot without Online aggregation
MAX can be pipelined (hope that data is not sorted)
AVG cannot be on more nodes without batching

----

\paragraph{Implementing nested queries in Squall.} Currently, Squall does not support nested queries. Actually, supporting nested queries in online fashion will incur many deletions of the previously produced tuples. Thus, a solution would be to batch tuples at the output of the nested part of the query for certain amount of time (configurable), in order to decrease network traffic incurred by sending/deleting the same tuple.

-----
\paragraph{Different Join strategies.} This includes implementing two join strategies: \begin{enumerate}
 \item \textbf{A broadcast join.} If we have join between two relations, out of which one is very small, it might be better if we broadcast the smaller relation across all the nodes performing the join. For a small period of time while the smaller relation is broadcasted we will produce no result tuples, but afterwards we will not be constrained by the number of different join keys in the smaller relation. In addition we can uniformly partition load from the bigger relation to a set of nodes performing join, regardless of the join keys. Relevant papers: Early hash join: a configurable algorithm for the efficient and early production of join results, R. Lawrence, VLDB 05.
 \item \textbf{Merge join.} If tuples arrive in the sorted order from both relations we will join, we can perform merge-join in online fashion. For example, this is satisfied for LINEITEM and ORDERS relations from TPCH. When you join all the tuples with some key \verb#x#, you can safely delete all the tuples from the both relations with the key less than \verb#x#. Thus, merge join requires much less space than a hash-based join. However, we have to be careful when parallelizing the operator over multiple nodes, such that the tuples with the same join key still goes to the same node.
\end{enumerate} 

\paragraph{Stream processing} Data stream processing: data arrives in streaming fashion; the state of the system is part of the recently seen data (say, a sliding or tumbling window over the stream), and we do queries over the stream using window semantics. A similar system: Esper(streaming SQL over storm) https://github.com/nathanmarz/storm/wiki/DSLs-and-multilang-adapters. More information: J Kang, J F Naughton, S D Viglas: Evaluating Window Joins over Unbounded Streams, ICDE 2003.
-------------

-----
\subsection{*Joins for online processing.} Star joins. MJoin. If we join LINEITEM and ORDERS, there is a guarantee that we essentially implement merge-join in an online fashion! Have to be careful with mulitple spouts reading the same file, but that's doable.

\subsection{*Batch processing.}
\begin{enumerate}
 \item \textbf {Combine batch and online due to space.} Sometimes there is no enough memory for materializing all the relations in the memory, so we have to perform queries in partly online, partly batch fashion. Implementation details: traffic light, prioritizing, Storm activate/deactivate.
 \item \textbf {Tradeoff between total execution time and onliness.} Sometimes prioritizing can be even faster (less tuples sent, less memory used at the same time, but huge latencies), as explained in Revisiting Pipelined, VLDB05. The problem is the measure for updating the final result. For example, as in Hive optimization i, we can have aggregation on two levels (first level can be collocated with join), and we choose between full execution time and onliness. If we do in batches, we solve the skew problem (but for TPCH queries BalancedStreamGrouping is enough). Implementation details: ACK need to be send only one level below, Storm 0.7.0 has Batch Bolt abstraction and TransactionalSpout.
 \item \textbf{Join strategies for batch processing.} Distributing very small relation (Early Hash Join paper, VLDB 05), has variants: (Jaql broadcast join strategy, shared memory across multiple nodes AND symmetric-fragment-and-replicate). Implementation details: Distributing can be implemented using CoordinatedBolt, BatchBolt.
\end{enumerate}
Implementation details: We can play with batches by combining $MAX_SPOUT_PENDING$ and $MESSAGE_TIMEOUT_SECS$ from SystemParameters.java. Tutorial how to write its own OutputCollector is here: $http://groups.google.com/group/storm-user/browse_thread/thread/31a81ce7ebedd878$.

\subsection{Inequalities.} Compare to Processing Theta-Joins using MapReduce,SIGMOD 11. Our approach is described in Generalized Joins section in Demo 2012 paper:
\begin{enumerate}
 \item Grid-based
 \item Traffic Light (SrcJoiner fits better, Storm 0.6.1 offers activate/deactivate). Experiment with switch time and ACK (one level is enough).
 \item Dynanically change the matrix-to-reducer mapping (Mohammed)
 \item In equijoins, when skew occur, such that we have 97\%, 2\%, 1\% of three different keys, we might end up using ThetaJoin for the first key, and the standard equijoin implementation for the other keys. If I know the statistics, and there are many hashes, I can load-balance automatically in Squall.
\end{enumerate}

\subsection{Database statistics and prediction.}
\begin{enumerate}
 \item \textbf{*Partition pruning.} Partition pruning (from Hive): do not run DataSources which do not satisfy SelectionPredicate at all (i.e. if tuples are ordered on a join key).
 \item \textbf{Profiling} Profiling is necessary for acquire parallel system parameters used in cost-based optimization (execution time for different queries, communication cost for a single tuple etc.). Test memory allocation on small database and then generate query plan for large data sizes, including expected performance and the scalability limitations.
 \item \textbf{Histograms} Using database statistics, we can predict main memory occupation on each node.
\end{enumerate}

\subsection{Adaptive query processing engine (in case of failure).}
\begin{enumerate}
 \item \textbf{*Node reusing.} When NATION is done why we don't reuse the physical node for some other processing? 1) For example we can have a ``Spout  master'' which will do the sam job as MapReduce master - it will tell who will take which part of the file. For that we need customStreamGrouping on the each bolt. Probably bad performance, because each bolt will connect to each spout. This means each spout has to decide for each bolt indipendently whether to send it or not. Maybe we can simply hardcode switching a Nation spout to a Lineitem spout? 2) Storm rebalance won't help, because it will not repartition the data on the worker nodes. 
 3) Should nation be from single input duplicated or is it more efficient for each of them to have its own selector/projector etc. Self-join, how much we loose if a single component sends to two components? The problem is that, if we use default stream ids (as we need for other parts of Squall), we have to send tuples relevant for both bolts, and then inside bolt do more filtering. Not worthed for saving a single one in ~50, and in our benchmarks, it occurs only in TPCH7, 8. We might even have performance penalty, because the relation with smaller selectivity will send slower, because it has to go step by step with other selectivity (not in nation, though). Broadcast join is more appropriate, and it also saves one node.
 \item \textbf{Adaptive field grouping} We could also collocate more keys for which we know that cardinality is small on a single node (again, for TPCH queries BalancedStreamGrouping is enough). 
 \item \textbf{Expanding the number of nodes used for an operator.} There are two scenario when chaning the component parallelism is necessary: 1) To react on a wrong cardinality estimate or we don't know cardinalities ahead of time at all, as in stream processing 2) When the operator reach the maximum heap size per each node. In a way similar to Mohammed's, we can poll in more nodes. (The question is whether we have more nodes.)  This project is correlated to ``Secondary storage''. 
 \item \textbf{Multiple queries} can coexist at runtime. We might use same spouts (and even bolts) for multiple queries at the same time. What if the only difference is different Aggregation at the end? Take a look at ``SharedDB: Killing One Thousand Queries With One Stone'', VLDB 2012, and ``Performance Prediction for Concurrent Database Workloads'', SIGMOD 2011.
 \item \textbf{Failures} Use epochs, no blocking, but much more book-keeping (in combination with no ACK approach). Or just transactional spouts (Storm 0.7.0) along with Kafka. Check Hyracks paper. Can we accept certain number of tuples to fail?
 \item \textbf{Adaptive number of nodes for an operator.} Similar to NEPHELE/PACTS: ``We plan to make use of that fact and defer parts of the compilation until runtime.''
\end{enumerate}

\subsection{Stream processing} Data stream processing: data arrives in streaming fashion; the state of the system is part of the recently seen data (say, a sliding or tumbling window over the stream), and we do queries over the stream using window semantics. More information: J Kang, J F Naughton, S D Viglas: Evaluating Window Joins over Unbounded Streams, ICDE 2003.

\subsection{Approximation techniques} Very useful when nested query has SUM. Why we are not doing approximation - what if we don't have full file ahead. How to learn about statistics when we spread around many input nodes? How to make processed data representative? And still preserve locality? 20\% of data processed doesn't mean 20\% of the result. Not just statistics, but also join intermediate size.

\subsection{Broad ideas}
\vspace{2mm}
\begin{enumerate}
 \item Optimizer for different HW. 
 \item Add more operators: Support for loops in query plans. Machine learning operators (Madskills paper). The alternative is Programming language approach - start from all the operators and do some kind of heuristics.
 \item Support more than database operators, such as analytics operators (MADLIB, R frontend).
\end{enumerate}


---------