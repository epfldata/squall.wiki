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

## Advanced optimization for Cluster Mode: reduce .jar file sent across the cluster

The jar file submitted to a cluster (`squall-2.0-standalone.jar`) should be as small as possible, because it's going to be sent not only from a local node a Storm nimbus (master node), but also from the Storm nimbus to all the cluster nodes. We will save space by bundling only necessary source code to `squall-2.0-standalone.jar`, and placing all the necessary libraries on the cluster. The following steps has to be taken:

1. `INSTALL_DIR/contrib/trove-3.0.2.jar` has to be copied to all the cluster nodes in `STORM_INSTALL_DIR/storm-0.7.0/lib`.

2. `INSTALL_DIR/contrib/jsql-0.7.0.jar` has to be copied on *local machine* at `INSTALL_DIR/storm-0.7.0/lib`.

3. A change in project.clj.

Lines from project.clj:

      :dependencies [
        [jsqlparser "0.7.0"]
        [trove "3.0.2"]
                  ]
    
    :dev-dependencies [
         [storm "0.7.0"]
                      ])

have to be changed to:

    :dev-dependencies [
        [jsqlparser "0.7.0"]
        [trove "3.0.2"]
        [storm "0.7.0"]
                      ])

4. After these changes, Storm has to be restarted on the cluster.