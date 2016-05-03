The code can be compiled by running

```bash
  $ sbt compile
```

The command for generating the Squall jar (`squall-core/target/squall-0.2.0.jar`) is:
```bash
  $ sbt package
```
The `recompile.sh` from the `bin` directory contains only `sbt package`. You can add your code to some of the Squall source code directories, and it will be included in the compilation process.

In addition, if you want to package **only** the dependencies (`squall-core/target/squall-dependencies-0.2.0.jar`), please run the following command:
```bash
  $ sbt assemblyPackageDependency
```

Finally, if you want to include the dependencies in a jar (`squall-core/target/squall-standalone-0.2.0.jar`):
```bash
  $ sbt assembly
```

If something doesn't work as expected, check the [troubleshooting](https://github.com/epfldata/squall/wiki/Troubleshooting) section or [open an issue](https://github.com/epfldata/squall/issues/new).