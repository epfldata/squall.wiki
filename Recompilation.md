In order to recompile the code, you need to have Internet access on your local
machine, due to the fact that some libraries are downloaded from web repositories. Our compilation procedure uses `Leiningen` and `maven2`, tools akin to make.
`Leiningen` is available in `INSTALL_DIR/bin/lein`, more information about the
tool can be found at <https://github.com/technomancy/leiningen>. You need
to install `maven2`, for example from <http://maven.apache.org/download.html>. The reason why we use these tools is that they enable us to generate a single jar not only with source code, but also with third-party libraries. This is necessary in Cluster Mode, where we have to submit a single jar with all the
non-Storm dependencies in the bundle.

The source code is available in `INSTALL_DIR/dip/Squall/src` and `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/src`.
You can add any package/class in these directories, and it will be compiled by the
following commands:

    cd $INSTALL_DIR/bin
    ./recompile.sh

The output of this command is a jar file:
`INSTALL_DIR/compilation/squall-2.0-standalone.jar` (it will overwrite the
old version of the same jar).

After you run recompile.sh for the first time, you do not need Internet
access to download packages - they will be already in place. Thus, you can
safely comment out the following lines from recompile.sh:

    mvn install:install-file -DgroupId=jsqlparser -DartifactId=jsqlparser -Dversion=0.7.0 -Dpackaging=jar -Dfile=../lib/jsqlparser-0.7.0.jar
    ../bin/lein clean
    ../bin/lein deps

Alternatively, you can create a Java project in your favorite Java environment (Eclipse, NetBeans, ...), import the source code from `INSTALL_DIR/dip/Squall/src`,
reference to the following set of jars (exactly in this order):

1. all the jar files inside `INSTALL_DIR/storm-0.7.0/lib/`

2. `INSTALL_DIR/storm-0.7.0/storm-0.7.0.jar`

and run Squall directly from a Java environment (do not use `squallLocalRun.sh`!).
In addition, you have to specify `main.Main` as the main class, and the only argument is the config file full path.

If you use third-party libraries (as we do in SQLplugin, which we explain
later), and run your code in Cluster Mode, *you would not be able to run
Squall directly from your Java environment*. This is due to the fact that your
Java environment would not create a single jar file with all non-Storm dependencies. In that case, you have to use `squallClusterRun.sh`, which uses `/squall-2.0-standalone.jar`.