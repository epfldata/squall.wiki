##Assigning Storm components to Nodes

In the Storm terminology, a logical component which generates tuples (or reads
from a file) and propagates them further down the system, is called Spout, and
all other components are denoted as Bolts. A Spout contains the `nextTuple`
method, which sends tuples down the topology, and Bolt contains `execute(Tuple)`
method which processes a tuple and/or sends it further down.

From the Storm documentation: 

> Each spout or bolt executes as many tasks across the cluster. Each task corresponds to one thread of execution, and stream groupings define how to send tuples from one set of tasks to another set of tasks.

However, each task executes sequentially - that is, `nextTuple` or `execute(Tuple)`
are not called, until the processing of the previous tuple is done. You can set
the parallelism for each component using the config files that we will explain
later, as well as the total number of workers allocated.
From the Storm documentation: 

> Topologies execute across one or more worker processes. Each worker process is a physical JVM and executes a subset of all the tasks for the topology. For example, if the combined parallelism of
the topology is 300 and 50 workers are allocated, then each worker will execute
6 tasks (as threads within the worker). Storm tries to spread the tasks evenly across all the workers.

------
Two logical components can be interconnected by an arbitrary function (e.g. by a hash function of some field in a tuple). In Storm terminology, these interconnections
are called *stream groupings*. Stream groupings offer more flexibility than the
corresponding ones in Online MapReduce [1]. Specifically, Storm offers the user
the possibility to reason about his system in terms of a DAG of components that
contain arbitrary code and can be arbitrarily interconnected. A DAG of these
logical components submitted to a parallel execution environment is denoted as
a *topology*. A topology is executed indefinitely, until a user explicitly kills it.

-------

Storm, by default, writes the final result nowhere, but we override this in
Squall so that the last component prints the result by default. Where this result
is stored depends on the Mode you are running Squall in (more details in the
next section).

----
{Statically assigning nodes to hashes} 
-----
### Can we write the result in the cluster on a single node?
batching

For example, as in Hive optimization i, we can have aggregation on two levels (first level can be collocated with join), and we choose between full execution time and onliness. If we do in batches, we solve the skew problem (but for TPCH queries BalancedStreamGrouping is enough).
------
DIP_NUM_ACKERS< MAX_SPOUT_PENDING
Implementation details: We can play with batches by combining $MAX_SPOUT_PENDING$ and $MESSAGE_TIMEOUT_SECS$ from SystemParameters.java.
---
{Collocating join and aggregation on a single node} - 
----
### acking
s
-----
### How to know we run out of memory?

*Note that you cannot run arbitrary large database with
small component parallelism*. Your component might need to store more data
than the maximum heap size for Squall/Storm process. This can be manifested by
encountering errors such as “failing message”. This behavior is not manifested
with an `OutOfMemoryError`, rather when the used memory is close to this
amount, the system slows down drastically, and the topology fails some tuples
due to exceeded timeouts.

Your component might need to store more data
than the maximum heap size for Squall/Storm process. This can be manifested by
encountering errors such as “failing message”. This behavior is not manifested
with an `OutOfMemoryException`, rather when the used memory is close to this
amount, the system slows down drastically, and the topology fails some tuples
due to exceeded timeouts.

Your component might need to store
more data than the maximum heap size for Squall/Storm process, which is currently 1GB. This behavior is not manifested with an `OutOfMemoryException`,
rather when the used memory is close to this amount, the system slows down
drastically, and the topology fails some tuples due to exceeded timeouts. What
is the scalability limit depends not only on database size, but also on query.
Some queries might have an operator which have to materialize almost the whole
database.

### To ack or not to ack?

`DIP_ACK_EVERY_TUPLE` refers to a way we ensure that the processing is done, so the final result and the full execution time can be acquired. If the parameter is set to true, that means we ack each and every tuple. If this is set to false, each StormDataSource sends a special message as the last tuple. This message flushes all the previous communication. The latter approach is much more efficient, but the latencies from the UI cannot be obtained, and more importantly, it also might lead to buffer overflow in the underlying communication libraries.

This incurs in average 2x speedup, but you loose the information about latencies from the UI, and more importantly, it also might lead to buffer overflow in the underlying communication libraries.

If you set this parameter to 0, each DataSourceComponents will send the ack message only at the very end. This incurs in average 2x speedup, but you loose the information about latencies from the UI, and more importantly, it also might lead to buffer overflow in the underlying communication libraries.

----