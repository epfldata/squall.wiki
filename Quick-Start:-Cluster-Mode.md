recompile from Query Plans
------
Installation on the cluster - find a link

## 5.3 Query Plans and config files: Cluster Mode
The script for running SQLplugin in Cluster Mode is `pluginSQLClusterRun.sh`.
As you can see in `bin/pluginSQLClusterRun.sh`, there is a parameter specifying a path to a config file. By default, `1G_hyracks_parallel` is used. You can
find more examples of config files in `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs`.

To run SQLplugin in Cluster Mode, you need to set up `DIP_TOPOLOGY_NAME_PREFIX`
to “teamX”, where x is your team number in the config file you use. If you do
not set this parameter, multiple groups might try to run topologies with the
same name at the same time, so Storm will prevent all of them from execution,
except one. Then, run the following commands:

    cd $INSTALL_DIR/bin
    ./pluginSQLClusterRun.sh $CONFIG_FILE

where CONFIG_FILE is a file from `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs`
which ends up with _parallel. If you do not want to use scripts, you can, for
example, run the following commands:

    cd $INSTALL_DIR/bin
    ../storm-0.7.0/bin/storm jar ../compilation/squall-2.0-standalone.jar main.ParserMain ../dip/SQLtoQueryPlanPlugin/confs/1G_hyracks_parallel

The result have to be the same as for before:

    The result for topology `teamX_1G_hyracks_parallel`
    Component OPERATOR0:
    Iteration 1500000:
    FURNITURE = 299461
    BUILDING = 303959
    MACHINERY = 298980
    HOUSEHOLD = 300147
    AUTOMOBILE = 297453

The content of `1G_hyracks_parallel` is presented here:

    DIP_DISTRIBUTED true
    DIP_QUERY_NAME hyracks

    DIP_TOPOLOGY_NAME_PREFIX teamX
    DIP_DATA_ROOT /export/home/avitorovic/queries/tpch/
    DIP_SQL_ROOT ../dip/SQLtoQueryPlanPlugin/SQLqueries/

    # DIP_DB_SIZE is in GBs
    DIP_DB_SIZE 1
    DIP_MAX_SRC_PAR 4

    #below are unlikely to change
    DIP_EXTENSION .tbl
    DIP_READ_SPLIT_DELIMITER \|
    DIP_GLOBAL_ADD_DELIMITER |
    DIP_GLOBAL_SPLIT_DELIMITER \|

    DIP_ACK_EVERY_TUPLE true
    DIP_KILL_AT_THE_END true
    #used only in distributed mode
    DIP_NIMBUS_HOST icdatasrv2
    DIP_STORM_ZOOKEEPER_SERVERS icdatasrv2

Config file `1G_hyracks_parallel` is the same as in `0.1G_hyracks_serial`,
except:

1. `DIP_DISTRIBUTED` is set to true.

2. `DIP_TOPOLOGY_NAME_PREFIX` has to be set to “teamX”, where x is your
team number.

3. `DIP_DATA_ROOT` refers to a location on the cluster.

4. `DIP_MAX_SRC_PAR` is set to 4 to exploit parallelism in the cluster.

As before, *you cannot run arbitrary large database with small component
parallelism*. The way you control it here is through `MAX_SRC_PAR` parameter -
the larger the parameter is, bigger database can be processed.