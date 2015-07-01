The functional frontend provides a Scala REPL (read-eval-print loop) that allows to interactively construct query plans. The REPL is based on the sbt console mode, and can be started from the main Squall directory, where `build.sbt` is placed, with `sbt "functional\console"` on Windows or `sbt functional/console` on Linux/OSX.

This will launch a console and automatically import and setup Squall. After compiling and packaging, you should see something like this:

```scala
[info] Starting scala interpreter...
[info] 

 ____   ___  _   _   _    _     _
/ ___| / _ \| | | | / \  | |   | |
\___ \| | | | | | |/ _ \ | |   | |
 ___) | |_| | |_| / ___ \| |___| |___
|____/ \__\_\\___/_/   \_|_____|_____|

Type "help" for Squall related help

import ch.epfl.data.squall.query_plans.QueryBuilder
import ch.epfl.data.squall.api.scala.SquallType._
import ch.epfl.data.squall.api.scala.Stream._
import ch.epfl.data.squall.api.scala.TPCHSchema._
REPL: ch.epfl.data.squall.api.scala.REPL = ch.epfl.data.squall.api.scala.REPL@5bcdcffb
import REPL._
Welcome to Scala version 2.11.6 (OpenJDK 64-Bit Server VM, Java 1.7.0_79).
Type in expressions to have them evaluated.
Type :help for more information.

scala>
```

As an example, we can type the [Hyracks Query](https://github.com/epfldata/squall/blob/master/squall-functional/src/main/scala/ch/epfl/data/squall/api/scala/queries/ScalaHyracksPlan.scala) and submit it.

```scala
scala> val customers = Source[Customer]("customer").map { t => (t.custkey, t.mktsegment) }
customers: ch.epfl.data.squall.api.scala.Stream.Stream[(Int, String)] = MappedStream(Source(customer),<function1>)

scala> val orders = Source[Orders]("orders").map { _.custkey }
orders: ch.epfl.data.squall.api.scala.Stream.Stream[Int] = MappedStream(Source(orders),<function1>)

scala> val join = (customers join orders)(_._1)(x => x)
join: ch.epfl.data.squall.api.scala.Stream.JoinStream[((Int, String), Int)] = JoinedStream(MappedStream(Source(customer),<function1>),MappedStream(Source(orders),<function1>),<function1>,<function1>)

scala> val agg = join.groupByKey(x => 1, _._1._2)
agg: ch.epfl.data.squall.api.scala.Stream.TailStream[((Int, String), Int),String,Int] = GroupedStream(JoinedStream(MappedStream(Source(customer),<function1>),MappedStream(Source(orders),<function1>),<function1>,<function1>),<function1>,<function1>)

scala> val plan = agg.execute(conf)
43473 [run-main-0] INFO  ch.epfl.data.squall.storage.BasicStore - SquallStorage: Initializing store of size 4096 MB with UniqStoreId: Store#1
43476 [run-main-0] INFO  ch.epfl.data.squall.storage.AggregationStorage - Initialized Aggregation Storage with uniqId = Store#1
Reached Joined Stream
Reached Mapped Stream
Reached Source
   adding operator: ch.epfl.data.squall.api.scala.operators.ScalaMapOperator@69247047
Reached Mapped Stream
Reached Source
   adding operator: ch.epfl.data.squall.api.scala.operators.ScalaMapOperator@29ad8fdb
plan: ch.epfl.data.squall.query_plans.QueryBuilder = ch.epfl.data.squall.query_plans.QueryBuilder@3450e6b9
```

The plan can be submitted with `submit(plan)`. This will use the configuration in `~/.storm/storm.yaml` to connect to the cluster and submit the query plan. At this moment it is not possible to run the REPL queries in local mode.

The REPL is not limited to the functional frontend: you can import and use the imperative interface to build the plan and submit it in the same way.