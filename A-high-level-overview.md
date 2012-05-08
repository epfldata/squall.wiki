Squall is an online query processing tool built on top of Storm (<https://github.com/nathanmarz/storm>). Similar to how Hive provides SQL syntax on top of Hadoop for doing batch processing, Squall executes SQL queries on top of Storm for doing online processing. 

Squall is being actively developed by several contributors from EPFL DATA lab, and from the students taking our database class. Currently, Squall is in pre-beta stage. We provide a binary containing compiled Java classes, so it can be run out of the box. The source code and the binary are open-source and free of charge.

Squall translates a SQL query into a query plan consisting of a DAG of Relational Algebra operators. Each operator is implemented as a Storm component (Spout or Bolt), so that the query plan is executed as a Storm topology. Currently, we have implemented a heuristic-based optimizer which generates bushy plans.

Squall scales very well since we try to scale out each operator (including reading tuples from a file) to many nodes. In addition, Squall chains multiple operators on each node, in a similar fashion to how Nephele/PACT does the same for batch processing.

Squall is a main-memory system. In a situation when we run out of memory, an OutOfMemory exception is thrown, or we simply may exceed predefined timeouts for processing tuples due to very high GC cost. However, we are currently working on a secondary storage implementation.

In contrast to batch processing, all the components are active and processing tuples all the time. In
other words, there is no stage that waits for the completion of its precursor
stage. Storm is an online processing system, allowing a user to specify logical
components and their allocation and interconnection in the cluster. A logical
component might be executed on multiple physical nodes. Thus, data parallelism is achieved by executing
the same code on multiple physical nodes. 

The following operators are supported: Selection, Projection, Distinct, Aggregation (Sum, Count and Average) and Join. All the operators have the
expected semantics. Selection and Projection work “on-the-fly”, as soon as a
tuple arrives it is processed. Distinct and Aggregation operators need to store a
state that is constantly updated. Each operator can be executed on a separate
logical component, but inside a single logical component we can also pipeline
the output of one operator to the input of another. The class ChainOperator 
is responsible for this. The Join operator supports arbitrary equijoins and it
works as follows: tuples with the same key have to be processed within a single
node. Thus, it is guaranteed that the Join operator nodes will not have to communicate in order to produce the result. When a tuple arrives on a node, it is
appended to the materialization of the corresponding relation and joined with
the materialization of the opposite relation. For equijoins, it is quite efficient,
since materializations are stored as hash tables containing join condition value
as the key. This algorithm is essentially a version of Hash Ripple Join([2])
executing concurrently at multiple nodes. Our version of Hash Ripple Join provide a correct result for tuples seen so far (tuples which fully propagated). In
contrast to its traditional counterpart, our version does not do sampling of the
input tuples, yet it processes them as they arrive.

-----
acking
-----
