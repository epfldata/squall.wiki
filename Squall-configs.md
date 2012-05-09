Note that a different main class is invoked here than for Squall. Here, the
config file looks slightly different:

    DIP_DISTRIBUTED false
    DIP_QUERY_NAME hyracks

    DIP_TOPOLOGY_NAME_PREFIX teamX
    DIP_DATA_ROOT /path/to/tpch/on/local/machine/
    DIP_SQL_ROOT ../dip/SQLtoQueryPlanPlugin/SQLqueries/

    # DIP_DB_SIZE is in GBs
    DIP_DB_SIZE 0.1
    DIP_MAX_SRC_PAR 1

    # below are unlikely to change
    DIP_EXTENSION .tbl
    DIP_READ_SPLIT_DELIMITER \|
    DIP_GLOBAL_ADD_DELIMITER |
    DIP_GLOBAL_SPLIT_DELIMITER \|

    DIP_ACK_EVERY_TUPLE true
    DIP_KILL_AT_THE_END true
    #used only in distributed mode
    DIP_NIMBUS_HOST icdatasrv2
    DIP_STORM_ZOOKEEPER_SERVERS icdatasrv2

We will explain here only the parameters that have different semantics than
before. A database path is built by the concatenation of `DIP_DATA_ROOT`,
`DIP_DB_SIZE` and `G` string. We needed `DIP_DB_SIZE` separately because our optimizer uses this information for allocating parallelism for logical components.
This is why you cannot specify the parallelism via the `COMPONENT_NAME_PAR`
syntax. The only way you can control parallelism is via `DIP_MAX_SRC_PAR`. For
small relations (less than 100 tuples) the parallelism is 1, and for all others the
parallelism is set to `DIP_MAX_SRC_PAR`. The parallelism for Bolts is set automatically, taking into account the position of a component in the query plan,
such that there is no bottleneck with the minimal number of nodes used. As before, *you cannot run arbitrary large database with small component parallelism*.
The way you control it here is through `MAX_SRC_PAR parameter` - the larger the
parameter is, bigger database can be processed. `DIP_SQL_ROOT` is the absolute
path for SQL queries *on your local machine*. `DIP_ACK_EVERY_TUPLE` refers to a way we ensure that the processing is done, so the final result and the full execution time can be acquired. If the parameter is set to true, that means we ack each and every tuple. If this is set to false, each StormDataSource sends a special message as the last tuple. This message flushes all the previous communication. The latter approach is much more efficient, but the latencies from the UI cannot be obtained, and more importantly, it also might lead to buffer overflow in the underlying communication libraries.