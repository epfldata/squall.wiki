Squall is an online query processing tool built on top of Storm (<https://github.com/nathanmarz/storm>). Similar to how Hive provides SQL syntax on top of Hadoop for doing batch processing, Squall executes SQL queries on top of Storm for doing online processing. In the long term, Squall is intended to move beyond SQL and to become an online analytics engine that supports statistics languages such as R.

Squall translates an SQL query into a query plan consisting of a DAG of Relational Algebra operators. Each operator is implemented as a Storm component (Spout or Bolt), so that the query plan is executed as a Storm topology. We have implemented several query optimizers, including a rule- and cost-based optimizer. More information can be found at [Query Optimizers](https://github.com/epfldata/squall/wiki/Query-Optimizers).

Storm offers us a possibility to specify `parallelism` for each component (on how many physical nodes the same component will execute) and interconnection among them. Our query optimizer automatically assigns parallelism for each component. In addition, Squall chains multiple operators on each node, such that the output of an operator is pipelined to the input of another, in a similar fashion to how Nephele/PACT [1] does for batch processing.

Internally, Squall contains the following Relational Algebra operators: Selection, Projection, Distinct, Aggregation and Join. All the operators works “on-the-fly”, as soon as a
tuple arrives it is processed. Distinct and Aggregation operators need to store a
state that is constantly updated. The Join operator supports arbitrary equijoins and it
works as follows: tuples with the same key have to be processed within a single
node. Thus, it is guaranteed that the Join operator nodes will not have to communicate in order to produce the result. When a tuple arrives on a node, it is appended to the materialization of the corresponding relation and joined with the materialization of the opposite relation. For equijoins, it is quite efficient,
since materializations are stored as hash tables containing join condition value
as the key. This algorithm is essentially a version of Hash Ripple Join [2]
executing concurrently at multiple nodes. Our version of Hash Ripple Join provide a correct result for tuples seen so far (tuples which fully propagated). In contrast to its traditional counterpart, our version does not do sampling of the input tuples, nor it provides error estimates, yet it processes them as they arrive.

In addition to the Hash Ripple Join, the latest version of Squall includes an implementation of the Theta-Join algorithm presented in the paper "Processing Theta-Join using MapReduce" [3]. The main advantage of Theta-Join is that by design, it allows any kind of join, not only equijoins. The tuples are indeed distributed among the nodes in a random way, while respecting a certain mapping that ensures that two joining tuples are sent to the same nodes. The Theta-Join implementation is also more performant when source data are skewed. To reduce its lookup time, Squall's implementation of ThetaJoin uses indexes that are built on the fly, based on the join condition. For example: having two relations R(A,B,C) and S(C,D,E) and the following join condition : R.C = S.C AND 3*R.A < S.D
In such case, hash-indexes are created on R.C and S.C and B+Tree indexes are created on R.A and S.D. Each new arriving tuple is stored in the corresponding index for future lookup and the indexes are updated.

Squall is a main-memory system. However, we are currently working on a secondary storage implementation.

Last, but not the least, Squall is a Java program which uses Storm’s Java libraries.

## References

[1] Battré, D., Ewen, S., Hueske, F., Kao, O., Markl, V., and Warneke, D. (2010). Nephele/PACTs: a programming model and execution framework for web-scale analytical processing. Proceedings of the 1st ACM symposium on Cloud computing 3, 119–130.

[2] P. J. Haas and J. M. Hellerstein, “Ripple joins for online aggregation,” in
Proceedings of the 1999 ACM SIGMOD international conference on Management of data, SIGMOD ’99, (New York, NY, USA), pp. 287–298, ACM, 1999.

[3] A. Okcan and M. Riedewald, "[Processing Theta-Joins using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf)"