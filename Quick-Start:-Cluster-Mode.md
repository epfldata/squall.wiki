Prerequistic is local mode.
-----
This section is a tutorial for installing and running Squall/Storm on the cluster. Squall is a Java program which use Storm’s Java libraries. The installation consists of the following steps (if you successfully run Squall in Local Mode, you can go straight to the step 3):

1. Put the content of install directory (not the directory itself) somewhere on your local machine. The directory where you put it will be denoted as `INSTALL_DIR`. `INSTALL_DIR` now contains 5 directories inside (`auxiliary`, `bin`, `compilation`, `dip` and `lib`). *Do not change directory structure. Otherwise scripts for installation/running would not work!*

1. Download Storm 0.7.0 from <https://github.com/nathanmarz/storm/downloads>, extract it, and put `storm-0.7.0` directory in `INSTALL_DIR`. Please note that you *have to*  use this version of Storm in order for Squall to run.


---

Before running Squall in Cluster Mode, you have to do the following:

1. Inside your home directory on your local machine, create `.storm` folder (do
not forget full stop at the beginning). Copy `INSTALL_DIR/auxiliary/storm.yaml`
to `~/.storm`. `~` refers to your home directory. This file contains Storm
parameters relevant for Cluster Mode, such as Storm Master node etc.
You should never change this file.

2. Inside `dip/Squall/confs/1G_hyracks_parallel` you have to set up
`DIP_TOPOLOGY_NAME_PREFIX` to “teamX”, where x is your team number. If
you do not set this parameter, multiple groups might try to run topologies
with the same name at the same time, so Storm will prevent all of them
from execution, except one.

-----

------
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


-----
In a situation when we run out of memory, an OutOfMemoryError exception is thrown, or we simply may exceed predefined timeouts for processing tuples due to very high GC cost. 

------
Storm by default does not write the final result anywhere, so we had to implement this in Squall. The final result is written by the nodes which executes the last component in the topology. In general, you need to aggregate the results from these nodes. However, in this example, the results are partitioned on the key, so the final value for a key is stored on a single node. You can simply use `INSTALL_DIR/bin/graspOutput.sh`, modify `MACHINE` parameter inside the file such that it reflects your cluster account, and
download all the output files. You can run the script as soon as the status of the topology in the web interface is set to “KILLED”. By the way, web interface keeps the statistics for killed topology for the number of seconds specified in `utilities.SystemParameters.MESSAGE_TIMEOUT_SECS` (150 seconds). If you want to dedicate a node for collecting the final result, please consult [Squall query plans vs Storm topologies](https://github.com/epfldata/squall/wiki/Squall-query-plans-vs-Storm-topologies), section _Can we write the result in the cluster on a single node?_.

Storm has only limited support for presenting errors in a web interface, so you might use the same script for reading the logs and finding errors.