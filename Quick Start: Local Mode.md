This section is a tutorial for installing Squall/Storm on your local machine.

First you need to download a Squall archive file from [here](https://github.com/epfldata/squall/zipball/master). Then, you have to extract the archive to a directory of your choice. In the further text, we will refer to this directory as `INSTALL_DIR`.

You can find SQL example queries in the `INSTALL_DIR/test/squall/sql_queries`
directory. There you can find [TPC-H](http://www.tpc.org/tpch/) `Q3`, `Q5`, `Q7`, `Q8`, `Q9` and `Q10` as well as the Hyracks query (a query over the TPC-H schema from [1]). If you want to write other queries for the same schema, make sure you consulted [Supported features](https://github.com/epfldata/squall/wiki/Supported-features). You can also write queries over some other schema, which you have to specify in source code in package `sql.schema`.

Now we will present the steps for running one of the provided queries:

1. Make sure that you have `Java 7` or later installed, and that it is on your system `PATH`. You can check both by running:

```bash
     java -version
```

1. Put the content of install directory (not the directory itself) somewhere on your local machine. The directory where you put it will be denoted as `INSTALL_DIR`. `INSTALL_DIR` now contains 6 directories inside (`bin`, `contrib`, `deploy`, `resources` , `src` and `test`). *Do not change directory structure. Otherwise scripts for installation/running would not work!*

1. Go to `INSTALL_DIR/bin` and run install script ( _please note that you will have working internet connection to complete this step, in order to download some libraries_ ):

```bash
    ./install.sh
```

Installation is now completed. The following commands run Squall:

```bash
    cd $INSTALL_DIR/bin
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