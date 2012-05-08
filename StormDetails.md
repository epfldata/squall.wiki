Squall translates a SQL query into a query plan consisting of a DAG of Relational Algebra operators. Each operator is implemented as a Storm component (Spout or Bolt), so that the query plan is executed as a Storm topology. Currently, we have implemented a heuristic-based optimizer which generates bushy plans.

In contrast to batch processing, all the components are active all the time. In
other words, there is no stage that waits for the completion of its precursor
stage. Storm is an online processing system, allowing a user to specify logical
components and their allocation and interconnection in the cluster. A logical
component might be executed on multiple physical nodes. Thus, data parallelism is achieved by executing
the same code on multiple physical nodes. 