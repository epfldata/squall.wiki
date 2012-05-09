### I want to use a Java environment. Is it possible?

You can create a Java project in your favorite Java environment (Eclipse, NetBeans, ...), import the source code from `INSTALL_DIR/dip/Squall/src` and `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/src`,
reference to the following set of jars (exactly in this order):

1. all the jar files inside `INSTALL_DIR/storm-0.7.0/lib/`

2. `INSTALL_DIR/storm-0.7.0/storm-0.7.0.jar`

and run Squall directly from a Java environment.

DDDDIn addition, you have to specify `main.Main` as the main class, and the only argument is the config file full path.

If you use third-party libraries (as we do in SQLplugin, which we explain
later), and run your code in Cluster Mode, *you would not be able to run
Squall directly from your Java environment*. This is due to the fact that your
Java environment would not create a single jar file with all non-Storm dependencies. In that case, you have to use `squallClusterRun.sh`, which uses `/squall-2.0-standalone.jar`.


-------
where CONFIG_FILE is a file from `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs`
which ends up with _serial. If you do not want to use scripts, you can, for
example, run the following commands:

    cd $INSTALL_DIR/bin
    java -cp ../compilation/squall-2.0-standalone.jar:../storm-0.7.0/lib/*:../storm-0.7.0/storm-0.7.0.jar main.ParserMain ../dip/SQLtoQueryPlanPlugin/confs/0.1G_hyracks_serial

-------------
Make sure you downloaded exactly Storm 0.7.0