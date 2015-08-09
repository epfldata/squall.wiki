# Using the current git version

The code is can be compiled by running

```bash
  $ sbt compile
```

Or, for generating the Squall jar (`squall-core/target/squall-0.2.0.jar`):
```bash
  $ sbt package
```

Additionally, if you want to include the dependencies in a jar (`squall-core/target/squall-standalone-0.2.0.jar`):
```bash
  $ sbt assembly
```

And finally, if you want to package **only** the dependencies (`squall-core/target/squall-dependencies-0.2.0.jar`):
```bash
  $ sbt assemblyPackageDependency
```

If something doesn't work as expected, check the [troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting) section or [open an issue](https://github.com/epfldata/squall/issues/new).

# Using the v0.2 release

In order to recompile the code, you need to have Internet access on your local
machine, due to the fact that some libraries are downloaded from web repositories. Our compilation procedure uses `Leiningen`, which is akin to `make`.
`Leiningen` is available in `squall-$VERSION/bin/lein`, more information about the
tool can be found at <https://github.com/technomancy/leiningen>. The reason why we use these tools is that they enable us to generate a single jar not only with source code, but also with third-party libraries. This is necessary in Cluster Mode, where we have to submit a single jar with all the
non-Storm dependencies in the bundle.

The source code is available in `squall-$VERSION/src`.
You can add any package/class in these directories, and it will be compiled by the
following commands:

    cd squall-$VERSION/bin
    ./recompile.sh

The output of this command is a jar file:
`squall-$VERSION/deploy/squall-2.0-standalone.jar` (if an old version of the jar exist, it will be overwritten).

## Advanced optimization for Cluster Mode: reduce .jar file size sent across the cluster

The jar file submitted to a cluster (`squall-2.0-standalone.jar`) should be as small as possible, because it's going to be sent not only from a local node Storm master node, but also from the Storm master to all the cluster nodes. We will save space by bundling only necessary source code to `squall-2.0-standalone.jar`, and placing all the necessary libraries on the cluster. The following steps have to be taken:

1. `squall-$VERSION/contrib/trove-3.0.2.jar` and `squall-$VERSION/contrib/bheaven-0.0.3` have to be copied to all the cluster nodes in `STORM_CLUSTER_INSTALL_DIR/storm-0.8.1/lib`.

2. `squall-$VERSION/contrib/jsql-0.7.0.jar` has to be copied on *local machine* at `squall-$VERSION/storm-0.8.1/lib`.

3. A change in project.clj.

Lines from project.clj:

      :dependencies [
        [jsqlparser "0.7.0"]
        [trove "3.0.2"]
        [bheaven "0.0.3"]
                  ]
    
    :dev-dependencies [
         [org.clojure/clojure "1.4.0"]
         [storm "0.8.0"]
                      ])

have to be changed to:

    :dev-dependencies [
        [jsqlparser "0.7.0"]
        [trove "3.0.2"]
        [bheaven "0.0.3"]
        [org.clojure/clojure "1.4.0"]
        [storm "0.8.0"]
                      ])

After these changes, Storm has to be restarted on the cluster.