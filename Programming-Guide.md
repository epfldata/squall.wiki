This page contains information about main Squall packages and classes:
* [squall-core](https://github.com/epfldata/squall/tree/master/squall-core/src/main/java/ch/epfl/data/squall) contains operators implementation and imperative and SQL interface. 
* [squall-examples](https://github.com/epfldata/squall/tree/master/squall-examples/squall-java-examples/src/ch/epfl/data/squall/examples/imperative) has query plans written using the imperative interface.
* [test](https://github.com/epfldata/squall/tree/master/test) contains small datasets (used for regressive testing and for example query plans), sql example queries, the expected results (used for checking correctness) and configuration files (which specify which query to run, on how many machines, etc.).

Next, we present the squall-core packages and classes:
* [operators]: Each operator runs on multiple nodes using data parallelism. An operator takes one tuple as an input and produces a stream of output tuples (an exception is [OneToOneOperator](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/operators/OneToOneOperator.java), that always produces a single output tuple). There exist selections, projections, aggregations (sum, count, average, distinct). [SampleOperator](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/operators/SampleOperator.java) randomly picks a desired percentage of its input. Sometimes it is handy to have an operator that is a proxy for a chain of operators, and for that we use [ChainOperator](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/operators/ChainOperator.java).
* [components](https://github.com/epfldata/squall/tree/master/squall-core/src/main/java/ch/epfl/data/squall/components): We collocate the connected operators that use the same partitioning scheme. We denote a pipeline of collocated operators as a [component](https://github.com/epfldata/squall/wiki/A-high-level-overview). Three main types of components are [DataSourceComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/DataSourceComponent.java), [OperatorComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/OperatorComponent.java) (which takes its input from exactly one component) and JoinerComponent. We support equi-joins ([EquiJoinComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/EquiJoinComponent.java)), theta-joins ([ThetaJoinComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/theta/ThetaJoinComponent.java)) and multi-way joins ([HyperCubeJoinComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/hyper_cube/HyperCubeJoinComponent.java)).[ComponentProperties](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/ComponentProperties.java) contains information about the component's operators and the connections to other components.
* [theta_joins]
* [expressions]
* [predicates]
* [window_semantics]
* [main]
* [query_plans]
* [storm_components]
* [storage]
* [api/sql](https://github.com/epfldata/squall/tree/master/squall-core/src/main/java/ch/epfl/data/squall/api/sql)
* [types]
* [visitors]
* utilities