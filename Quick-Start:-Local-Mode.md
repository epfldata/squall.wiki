This section is a tutorial for installing Squall/Storm on your local machine. Squall is a Java program which use Storm’s Java libraries. 

You can find SQL example queries in the `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/SQLqueries`
directory. There you can find [TPC-H](http://www.tpc.org/tpch/) Q3, Q5, Q7 and Q8, as well as the Hyracks query (a query over TPC-H schema from [1]). If you want to write other queries for the same schema, make sure you consulted [Supported features](https://github.com/epfldata/squall/wiki/Supported-features). You can also write queries over some other schema, which you have to specify in source code in package `schema`.

Now we will present the steps for running one of the provided queries:

1. Put the content of install directory (not the directory itself) somewhere on your local machine. The directory where you put it will be denoted as `INSTALL_DIR`. `INSTALL_DIR` now contains 5 directories inside (`auxiliary`, `bin`, `compilation`, `dip` and `lib`). *Do not change directory structure. Otherwise scripts for installation/running would not work!*

1. Download Storm 0.7.0 from <https://github.com/nathanmarz/storm/downloads>, extract it, and put `storm-0.7.0` directory in `INSTALL_DIR`. Please note that you *have to*  use this version of Storm in order for Squall to run.

1. Open `INSTALL_DIR/dip/SQLtoQueryPlanPlugin/confs/0.1G_hyracks_serial` config file, and change `DIP_DATA_PATH` such that it points to a directory containing TPC-H databases of different sizes. For this example, you will need to have a TPC-H database with scalling factor 0.1 at `$DIP_DATA_PATH/0.1G` location.

1. Finally, run the following commands:
K

     The result for topology `0.1G_hyracks_serial`
     Component OPERATOR0:
     Iteration 150000:
     FURNITURE = 29074
     BUILDING = 31264
     MACHINERY = 30341
     HOUSEHOLD = 29462
     AUTOMOBILE = 29859

k
    cd $INSTALL_DIR/bin
    ./pluginSQLLocalRun.sh 0.1G_hyracks_serial

If everything is set up correctly, you will get something like this:

    The result for topology `0.1G_hyracks_serial`
    Component OPERATOR0:
    Iteration 150000:
    FURNITURE = 29074
    BUILDING = 31264
    MACHINERY = 30341
    HOUSEHOLD = 29462
    AUTOMOBILE = 29859

If this does not work for you, please consult [Local Mode Troubleshoot](https://github.com/epfldata/squall/wiki/Local-Mode-Troubleshoot).

In order to run Squall with a different query and/or different database size, please consult [Squall configs](https://github.com/epfldata/squall/wiki/Squall-configs).

## References
[1] V. R. Borkar, M. J. Carey, R. Grover, N. Onose, and R. Vernica, “Hyracks: A
flexible and extensible foundation for data-intensive computing.,” in ICDE
(S. Abiteboul, K. B ̈hm, C. Koch, and K.-L. Tan, eds.), pp. 1151–1162, IEEE Computer Society, 2011.