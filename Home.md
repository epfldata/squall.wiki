<!--
<p> &nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; &nbsp; &nbsp; &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;        <img style="float: center" align="middle" src="https://raw.githubusercontent.com/epfldata/squall/master/logo/logo.jpg"> </p>

![alt text][logo]
[logo]: https://raw.githubusercontent.com/epfldata/squall/master/resources/graphics/logo.jpg "Logo Title Text 2"
-->
# Squall

Squall is an online query processing engine built on top of [Storm](https://storm.apache.org/). Similar to how Hive provides SQL syntax on top of Hadoop for doing batch processing, Squall executes SQL queries on top of Storm for doing online processing. Squall supports a wide class of SQL analytics ranging from simple aggregations to more advanced UDF join predicates and adaptive rebalancing of load. It is being actively developed by several contributors from the [EPFL DATA](http://data.epfl.ch/) lab. Squall is undergoing a continuous process of development, currently it supports the following:

- [x] SQL (Select-Project-Join) query processing over continuous streams of data.
- [x] Full-history stateful computation (e.g. for approximate query processing: [Online Aggregation](http://en.wikipedia.org/wiki/Online_aggregation)).
- [x] Time based Window Semantics for infinite data streams, e.g., sliding window, tumbling window, and landmark window semantics.
- [x] Theta Joins: arbitrary complex join predicates, including inequality, band, and arbitrary UDF join predicates. This gives a more comprehensive support and flexibility to data analytics. For example, [Hive plans](https://cwiki.apache.org/confluence/display/Hive/Theta+Join) to support theta joins in response to user requests.
- [x] Usability: Squall exposes three interfaces for programming. A **SQL** interface that directly translates a sql query to a running topology, a **functional** interface that leverages the syntactic sugar of Scala, and an **imperative** interface that exposes additional control on toplogy design.
- [x] Out-of-Core Processing: HDFS connectivity. Can operate efficiently under limited memory resources through efficient disk based datastructures and indexes.
- [x] Throughput rates in millions of tuples/second and latencies in milliseconds measured on a 16 machine cluster. Scalable to large cluster settings.
- [x] Guarantees: At least-once or at most-once semantics. No support for exactly-once semantics yet, however it is planned for.
- [ ] Elasticity: Scaling out according to the load.
- [ ] DashBoard: Integrating support for real time visualizations. Work in progress.
- [ ] Continuous load balance and adaptation to data skew.

### Documentation
* [White paper](http://infoscience.epfl.ch/record/217286/files/paper.pdf)
* [Rationale](https://github.com/epfldata/squall/wiki/Rationale)
* [A High-Level Overview](https://github.com/epfldata/squall/wiki/A high-level overview)
* [Quick Start: Local Mode](https://github.com/epfldata/squall/wiki/Quick Start: Local Mode)
* [Quick Start: Cluster Mode](https://github.com/epfldata/squall/wiki/Quick Start: Cluster Mode)
* [Query optimization](https://github.com/epfldata/squall/wiki/Query-optimization)
* [Using the Squall REPL](https://github.com/epfldata/squall/wiki/Squall-REPL)
* [Imperative Squall interface](https://github.com/epfldata/squall/wiki/Imperative-Squall-interface)
* [Squall Query Plans to Storm Topologies](https://github.com/epfldata/squall/wiki/Squall-query-plans-to-Storm-topologies)
* [Theta-Join Usage & Implementation](https://github.com/epfldata/squall/wiki/Theta-Join-usage-&-implementation)
* Squall Configurations: [Local Mode Configurations](https://github.com/epfldata/squall/wiki/Squall-Local-Configs) and [Cluster Mode Configurations](https://github.com/epfldata/squall/wiki/Quick-Start:-Cluster-Mode)
* [Programming Guide](https://github.com/epfldata/squall/wiki/Programming-Guide)
* [Code Recompilation](https://github.com/epfldata/squall/wiki/Recompilation)
* [Supported Features](https://github.com/epfldata/squall/wiki/Supported features)
* [Stream Query Applications](https://github.com/epfldata/squall/wiki/Stream-Processing-Application)
* [Troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting)
* [Extension Ideas](https://github.com/epfldata/squall/wiki/Extension-Ideas)

### Contributing to Squall
We'd love to have your help in making Squall better. If you're interested, please communicate with us your suggestions and get your name to the [Contributors](https://github.com/epfldata/squall/wiki/Contributors) list.
Here is a [list](https://github.com/epfldata/squall/wiki/Extension-Ideas) of some current interests we have. 
All questions and suggestions are welcomed.