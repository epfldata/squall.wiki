This section is a tutorial for installing Squall/Storm on your local machine.

# Using the current git version
Squall is under continuous development at this point, and therefore to benefit from the latest improvements it is better to directly clone the repository from GitHub:

``` 
 $ git clone https://github.com/epfldata/squall.git
```

Currently, Squall building is managed by [sbt](http://www.scala-sbt.org/). No further installation is necessary after cloning, and you can build and test Squall by running

``` 
 $ sbt test
```

This should work as long as you have sbt installed. It will run the [local plan runner configurations](https://github.com/epfldata/squall/tree/master/test/squall_plan_runner/confs/local) and check the results. If this doesn't work, check the [troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting) section or [open an issue](https://github.com/epfldata/squall/issues/new).

If everything worked fine, you are ready to go! You will find further documentation in the rest of the wiki.


# Using the v0.2 release
First, download a Squall release from [here](https://github.com/epfldata/squall/releases) and extract the archive. This creates `squall-$VERSION` directory.

SQL example queries over [TPC-H schema](http://www.tpc.org/tpch/) are available in the `squall-$VERSION/test/squall/sql_queries` directory, including `Q3`, `Q5`, `Q7`, `Q8`, `Q9` and `Q10` as well as the Hyracks query (a query over the TPC-H schema from [1]). The schema is specified as a txt file in `squall-$VERSION/test/squall/schemas/tpch.txt`. A user can also easily provide its own schema. Before writing your own queries, please consult [Supported features](https://github.com/epfldata/squall/wiki/Supported-features).

Now we will present the steps for running one of the provided queries:

1. Make sure that you have `Java 7` or later installed, and that it is on your system `PATH`. You can check both by running `java -version`.

1. Run install script in `squall-$VERSION/bin` ( _please note that you will have working internet connection to complete this step, in order to download some libraries_ ):

```bash
    ./install.sh
```

Installation is now completed. The following commands run Squall:

```bash
    cd squall-$VERSION/bin
    ./squall_local.sh ../test/squall/confs/local/0_01G_hyracks_ncl
```

If everything is set up correctly, you will get something like this:
```bash
    All the tasks of the last component in total received 15000 tuples.
    FURNITURE = 3007 
    AUTOMOBILE = 2979 
    MACHINERY = 2536 
    BUILDING = 3706 
    HOUSEHOLD = 2772
```
If this does not work for you, or if you want to run Squall from a Java IDE, please consult [Troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting). If you want to recompile the code, please consult [Recompilation](https://github.com/epfldata/squall/wiki/Recompilation).

In order to run Squall with a different query and/or different database size, please consult [Squall Local Configs](https://github.com/epfldata/squall/wiki/Squall-local-configs).

## References
[1] V. R. Borkar, M. J. Carey, R. Grover, N. Onose, and R. Vernica, “Hyracks: A
flexible and extensible foundation for data-intensive computing.,” in ICDE
(S. Abiteboul, K. B ̈hm, C. Koch, and K.-L. Tan, eds.), pp. 1151–1162, IEEE Computer Society, 2011.