This section is a tutorial for running Squall/Storm on the cluster.

_Prerequisite:_ You have set up Storm to work in Local Mode successfully.

The installation steps are as follows:

1. Install Storm on the cluster. For more information, please consult [Setting up a Storm cluster](https://github.com/nathanmarz/storm/wiki/Setting-up-a-Storm-cluster).

1. You need to download Storm from <https://github.com/downloads/nathanmarz/storm/storm-0.7.0.zip> and extract it to `INSTALL_DIR`, such that `INSTALL_DIR/storm-0.7.0/` is a valid path. Please note that you *have to*  use this version of Storm in order for Squall to run.

1. Inside `INSTALL_DIR/test/squall/confs/cluster/1G_hyracks_parallel` you have to set up `DIP_DATA_ROOT` such that reflects the path to your TPC-H databases on the cluster. If you want, you can also set `DIP_TOPOLOGY_NAME_PREFIX`, but this is not mandatory. It is used for distinguishing different users possibly running the same query at the same time on the cluster.

1. Inside your home directory on your local machine, create `.storm` folder (do
not forget full stop at the beginning). Copy `INSTALL_DIR/resources/storm.yaml`
to `~/.storm`. `~` refers to your home directory. This file contains Storm
parameters relevant for Cluster Mode, such as Storm Master node etc. You will need to change this file if you are not using EPFL cluster.

1. From a local machine, you have to copy `INSTALL_DIR/resources/storm.yaml` on two locations on each node on the cluster:

* `STORM_CLUSTER_INSTALL_DIR/conf/`, and
* `~/.storm/`

Then, run the following commands:

    cd $INSTALL_DIR/bin
    ./squall_cluster.sh ../test/squall/confs/cluster/1G_hyracks_parallel

This time you will not obtain the result at command line, rather you will get you command prompt back as soon as the topology is submitted to the cluster. You can monitor the execution of your topology at <http://STORM_UI_SERVER:8080>. Here you can find various information such as information about active topologies and the number of tuples sent between Spouts and Bolts. Unfortunately, you can monitor your topology only in Cluster Mode.

Your topology will be killed after the final result is produced. You can also kill it explicitly:

    storm kill myTopologyName

Storm by default does not write the final result anywhere, so we had to implement this in Squall. The final result is written by the nodes which executes the last component in the topology. In general, you need to aggregate the results from these nodes. You can simply use `INSTALL_DIR/bin/graspOutput.sh`, modify `MACHINE` parameter inside the file such that it reflects your cluster account, and download all the output files. (If you are outside EPFL, you might need to change other parameters from the script as well.) You can run the script as soon as the status of the topology in the web interface is set to “KILLED”. By the way, web interface keeps the statistics for killed topology for the number of seconds specified in `plan_runner.utilities.SystemParameters.MESSAGE_TIMEOUT_SECS` (currently set to 150 seconds). If you want to dedicate a node for collecting the final result, please consult [Squall query plans vs Storm topologies](https://github.com/epfldata/squall/wiki/Squall-query-plans-vs-Storm-topologies), section _Can we write the result in the cluster on a single node?_.

Storm has only limited support for presenting errors in a web interface, so you might use the same script for reading the logs and finding errors.

The result has to be as follows:

    The result for topology `username_1G_hyracks_parallel`
    Component OPERATOR0:
    Iteration 1500000:
    FURNITURE = 299461
    BUILDING = 303959
    MACHINERY = 298980
    HOUSEHOLD = 300147
    AUTOMOBILE = 297453

If this does not work for you, please consult [Troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting). If you want to recompile the code, please consult [Recompilation](https://github.com/epfldata/squall/wiki/Recompilation).

In order to run Squall with a different query and/or different database size, please consult [Squall Cluster configs](https://github.com/epfldata/squall/wiki/Squall-cluster-configs).

If you are at EPFL, you can find more information about our cluster at [EPFL Cluster Information](https://github.com/epfldata/squall/wiki/EPFL%20cluster%20information).