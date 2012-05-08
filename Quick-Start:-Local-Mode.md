recompile from Query Plans
----
This section is a tutorial for installing Squall/Storm on your local machine, and
for invoking it properly on the cluster, where it is already installed.

Squall is a Java program which use Storm’s Java libraries.

The following steps are necessary for both modes:

1. Put the content of install directory (not the directory itself) somewhere on your local machine. The directory where you put it will be denoted as `INSTALL_DIR`. `INSTALL_DIR` now contains 5 directories inside (`auxiliary`, `bin`, `compilation`, `dip` and `lib`). *Do not change directory structure. Otherwise scripts for installation/running would not work!*

1. Download Storm 0.7.0 from <https://github.com/nathanmarz/storm/downloads>, extract it, and put `storm-0.7.0` directory in `INSTALL_DIR`. Please note that you *have to*  use this version of Storm in order for Squall to run.


-------------

SQLPlugin is a SQL parser which translates SQL directly to Squall query plans,
and then executes them. SQLplugin uses a heuristic-based query optimizer,
which translates SQL into a bushy query plan. After creating a query plan, it as-
signs a parallelism to each logical component. However, it has only a limited sup-
port for SQL syntax. We tested it for Hyracks, TPCH3, 5, 7 and 8 and it works.
You can find the SQL files in the `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/SQLqueries`
directory. The query optimizer does not recognize Oracle SQL syntax (in which
the TPCH queries are originally written), rather it supports only ANSI SQL
syntax (take a look at the SQLqueries examples).

The source code for this project can be found in `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/src` directory.

A prerequisite is that you run Squall successfully in both Local and Cluster
Modes. We already provided you with a third-party library we use for parsing
SQL queries: you can find it in lib/jsqlparser-0.7.0. If you compile from
command line, it is already included in the squall-2.0-standalone.jar. If
you run the plugin in Local Mode from a Java environment, you need to:

1. reference to `lib/jsqlparser-0.7.0`

2. include the source code from `dip/SQLtoQueryPlanPlugin/src`.

## 5.2 Query Plans and config files: Local Mode
The script for running SQLplugin in Local Mode is `pluginSQLLocalRun.sh`. As
you can see in `bin/pluginSQLLocalRun.sh`, there is a parameter specifying a
path to a config file. By default, `0.1G_hyracks_serial` is used. You can find
more examples of config files in `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs`.
In order to run SQLplugin in Local Mode, in the config file you use, you
must set `DIP_DATA_ROOT` such that it points to a directory containing TPCH
databases of different sizes (see the config file below for more explanations) and
then run the following commands:

    cd $INSTALL_DIR/bin
    ./pluginSQLLocalRun.sh $CONFIG_FILE

where CONFIG_FILE is a file from `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs`
which ends up with _serial. If you do not want to use scripts, you can, for
example, run the following commands:

    cd $INSTALL_DIR/bin
    java -cp ../compilation/squall-2.0-standalone.jar:../storm-0.7.0/lib/*:../storm-0.7.0/storm-0.7.0.jar main.ParserMain ../dip/SQLtoQueryPlanPlugin/confs/0.1G_hyracks_serial

The result have to be the same as for before:

    The result for topology `teamX_0.1G_hyracks_serial`
    Component OPERATOR0:
    Iteration 150000:
    FURNITURE = 29074
    BUILDING = 31264
    MACHINERY = 30341
    HOUSEHOLD = 29462
    AUTOMOBILE = 29859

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
