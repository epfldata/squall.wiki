### I want to use a Java environment. Is it possible?

You can create a Java project in your favorite Java environment (Eclipse, NetBeans, ...), import the source code from `INSTALL_DIR/dip/Squall/src` and `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/src`,
reference to the following set of jars (exactly in this order):

1. all the jar files inside `INSTALL_DIR/storm-0.7.0/lib/`

2. `INSTALL_DIR/storm-0.7.0/storm-0.7.0.jar`

You have to produce a single jar file which contains the compiled source code and `INSTALL_DIR/lib/jsqlparser-0.7.0` library. Then, you have to invoke `INSTALL_DIR/bin/pluginSQLLocalRun.sh`. For more information how to do this automatically during compilation/running process, please consult your Java environment documentation.

### I cannot run scripts. Is there an alternative?
Yes, there is, you can run the commands from the scripts directly from console:

    cd $INSTALL_DIR/bin
    java -cp ../compilation/squall-2.0-standalone.jar:../storm-0.7.0/lib/*:../storm-0.7.0/storm-0.7.0.jar main.ParserMain ../dip/SQLtoQueryPlanPlugin/confs/0.1G_hyracks_serial