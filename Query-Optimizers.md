We have implemented several query optimizers. There exist two major types: INDEX and NAME optimizers. The first one are quite simple, and they add projection operators after query plan is fully created. The later one is more sophisticated, each component decides on its output schema, so that it might send an expression out of a column, if only expressions are used down the hierarchy. In that case, we can easily implement pushing up selections and projections. The later also uses cardinality estimation to assign parallelism to components.

There are two INDEX optimizers:
* INDEX_SIMPLE: It generates lefty plans in the exactly the same order as specified in SQL query JOIN ON syntax. No projections except on the very last component.
* INDEX_RULE_BUSH: It generates bushy plans using heuristics.

In both cases, parallelism is generated using the position of a component in the hierarchy, and not by using cardinality information.

There are several NAME optimizers:
* NAME_MANUAL_PAR_LEFTY: Both query plan and parallelism is manually specified. 
* NAME_MANUAL_COST_LEFTY: Query plan is explicitly specified, as well as total parallelism for spouts.
* NAME_RULE_LEFTY: Query plan is built such that the smallest component which can be joined is joined first. Total parallelism of sources also has to be specified.
* NAME_COST_LEFTY: Query plan is built using Selinger-style optimization along using cardinality estimation. Pruning is based on minimum number of workers necessary for the same subplan. Total parallelism of sources also has to be specified.
* NAME_MANUAL_BATCHING: Query plan is optimizer for latency. Batch size for each component is set by the optimizer.