### I want to use a Java environment. Is it possible?

Yes, it is. First, you need to download Storm from [here](https://storm.apache.org/downloads.html) and extract it to `squall-$VERSION`, such that `squall-$VERSION/storm-0.8.1/` is a valid path. Please note that you *have to*  use this version or later of Storm in order for Squall to run. Then, you can create a Java project in your favorite Java environment (Eclipse, NetBeans, ...). Finally, you need to import the source code from `squall-$VERSION/src`, reference to the following set of jars (exactly in this order):

1. all the jar files inside `squall-$VERSION/storm-0.8.1/lib`

2. `squall-$VERSION/storm-0.8.1/storm-0.8.1.jar`

3. all the jar files from `squall-$VERSION/contrib`

Finally, select `src/sql/main/ParserMain.java` as the main class and specify full path to the config file as the only argument. This is enough for running Squall in Local Mode. 

For running Squall from an environment in Cluster Mode, you will also need to bundle all the jars from `squall-$VERSION/contrib` along with the source in the executable jar. Additionally, you need to invoke `squall-$VERSION/bin/squall_cluster.sh`. For more information how to do this automatically during compilation/running process, please consult your Java environment documentation.

### Run out of memory?

A component might need to store more data than the maximum heap size for Squall/Storm process. There are several ways how it can be manifested:
* `OutOfMemoryError` is thrown
* the topology executes more than usual, because of restarting a worker. This happens when Garbage Collection process is very inefficient, so that when it is triggered, Storm treats the worker as unavailable. Tuple dropping may occur as well. This can be revealed by inspecting the logs of Storm Master for "Reassigning ids[]" messages containing only one task in the brackets.

Note that scalability does not only depend on the database/window size, but also on the query. Some queries might have an operator which have to materialize almost the whole database.

To fix the problem, we might try one or more of the following:
* increase parallelism of the components
* increase `DIP_NUM_ACKERS` parameter (available only when Squall run manually specified query plans)

### I got "failing tuple" exception. What to do?
1. Check the _How to know we run out of memory?_ section.
2. Only in AckEveryTuple mode: The parameters `SystemParameters.MAX_SPOUT_PENDING` and `SystemParameters.MESSAGE_TIMEOUT_SECS` refer to the Storm parameters with the same name. In general, decreasing `MAX_SPOUT_PENDING` and increasing `MESSAGE_TIMEOUT_SECS` might prevent "failing tuples" exceptions to occur.