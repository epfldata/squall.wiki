This section is a tutorial for running Squall/Storm on a cluster. It assumes that you have set up a Storm cluster and that the [`storm` client is working](http://storm.apache.org/documentation/Setting-up-development-environment.html). This means that you have set up your `storm.yaml` correctly.

It is recommended that you first try this with a [virtual cluster (https://github.com/epfldata/squall/wiki/Setting-up-a-virtual-cluster-using-Wirbelsturm).

# Instructions for the current git version
To build the Squall .jar, from the repository main directory (the one containing the `build.sbt` file) run:
```bash
  $ sbt package
```
This will create the jar at `squall-core/target/squall-0.2.0.jar`, and you can submit it using the `storm` client. For example, you can specify Squall's main class and pass a Squall configuration as an argument:

```bash
  $ storm jar squall-core/target/squall-0.2.0.jar ch.epfl.data.squall.main.Main test/squall_plan_runner/confs/cluster/10G_z1_hyracks
```

It is also possible to get the Storm topology directly from the [QueryBuilder](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/query_plans/QueryBuilder.java#L105) or to submit the plan by using the [SquallContext helper functions](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/utilities/SquallContext.java#L98).

If something doesn't work as expected, check the [troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting) section or [open an issue](https://github.com/epfldata/squall/issues/new).

# Instructions for the v0.2 release

1. Install Storm on the cluster. For more information, please consult [Setting up a Storm cluster](https://github.com/nathanmarz/storm/wiki/Setting-up-a-Storm-cluster).

1. You need to download the latest Storm binaries from <https://storm.apache.org/downloads.html> and extract it to `squall-$VERSION`, such that `squall-$VERSION/storm-x.y.z/` is a valid path. Please note that you *have to* use Storm version 0.9.2-incubating or later in order for Squall to run.

1. Inside `squall-$VERSION/test/squall/confs/cluster/1G_hyracks` you have to set up `DIP_DATA_ROOT` such that reflects the path to your TPC-H databases on the cluster. If you want, you can also set `DIP_TOPOLOGY_NAME_PREFIX`, but this is not mandatory. It is used for distinguishing different users possibly running the same query at the same time on the cluster.

1. Change ~/.storm/storm.yaml appropriately 
<!---If you are outside EPFL, you need to change ~/.storm/storm.yaml. If you are at EPFL, this is done automatically by the install script. This file contains Storm parameters relevant for Cluster Mode, such as Storm Master node etc.--->

1. From a local machine, you have to copy `squall-$VERSION/resources/storm.yaml` on two locations on each node on the cluster:

* `STORM_CLUSTER_INSTALL_DIR/conf/`, and
* `~/.storm/`

Then, run the following commands:
```bash
    cd squall-$VERSION/bin
    ./squall_cluster.sh ../test/squall/confs/cluster/1G_hyracks
```

This time you will not obtain the result at command line, rather you will get your command prompt back as soon as the topology is submitted to the cluster. You can monitor the execution of your topology at <http://STORM_UI_SERVER:8080>. Here you can find various information such as information about active topologies and the number of tuples sent between Spouts and Bolts.

Your topology will be killed after the final result is produced. You can also kill it explicitly:
```bash
    storm kill myTopologyName
```
Storm by default does not write the final result anywhere, so we had to implement this in Squall. The final result is written by the nodes which executes the last component in the topology. In general, you need to aggregate the results from these nodes. You can simply use `squall-$VERSION/bin/graspOutput.sh`, modify `MACHINE` parameter inside the file such that it reflects your cluster account, and download all the output files. (You might need to change other parameters from the script as well.) You can run the script as soon as the status of the topology in the web interface is set to “KILLED”. The web interface keeps the statistics for a killed topology for the number of seconds specified in `plan_runner.utilities.SystemParameters.MESSAGE_TIMEOUT_SECS` (currently set to 150 seconds). If you want to dedicate a node for collecting the final result, please consult [Squall query plans vs Storm topologies](https://github.com/epfldata/squall/wiki/Squall-query-plans-vs-Storm-topologies), section _Can we write the result in the cluster on a single node?_.

Storm has only limited support for presenting errors in a web interface, so you might use the same script for reading the logs and finding errors.

The result has to be as follows:
```bash
    The result for topology `username_1G_hyracks`
    Component OPERATOR0:
    Iteration 1500000:
    FURNITURE = 299461
    BUILDING = 303959
    MACHINERY = 298980
    HOUSEHOLD = 300147
    AUTOMOBILE = 297453
```
If this does not work for you, please consult [Troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting). If you want to recompile the code, please consult [Recompilation](https://github.com/epfldata/squall/wiki/Recompilation).

In order to run Squall with a different query and/or different database size, please consult [Squall Cluster configs](https://github.com/epfldata/squall/wiki/Squall-cluster-configs).