_Prerequisite_ : the content of this page is a continuation of [Imperative Squall interface](https://github.com/epfldata/squall/wiki/Imperative-Squall-interface) and is based on the concepts detailed in it. Theta-Join concepts are presented in the publication from A. Okcan and M. Riedewald [Processing Theta-Join using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf) [1] and briefly described in our [Squall overview](https://github.com/epfldata/squall/wiki/A%20high-level%20overview).

This section is divided into two parts. The first part describes how query plans using Theta-Join can be written, more specifically how join conditions are specified, as it is the main difference compared to the standard hash-join. The second part provides explanation on how Theta-Join is implemented in Squall.

##Theta-Join query plans

Currently, query plans containing Theta-Joins cannot be automatically generated from SQL. Indeed, these query plans have to be specified manually, using [Imperative Squall interface](https://github.com/epfldata/squall/wiki/Imperative-Squall-interface). There is however a important difference when specifying the join component: instead of [EquiJoinComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/EquiJoinComponent.java), we use [ThetaJoinComponent](https://github.com/epfldata/squall/blob/master/squall-core/src/main/java/ch/epfl/data/squall/components/theta/ThetaJoinComponent.java).

Let's take an example query, based on the [TPC-H](http://www.tpc.org/tpch/) schema :
```sql
    SELECT SUM(LINEITEM.EXTENDEDPRICE)
    FROM LINEITEM, ORDERS
    WHERE 10*LINEITEM.EXTENDEDPRICE < ORDERS.TOTALPRICE
```

The join condition is an inequality predicate which is cannot be evaluated by traditional key partitioning as in equi-joins. This is typically a condition that can be handled by Theta-Join efficiently.

The configurations files from before can be used the same way but need a small addition. An estimated cardinality must be specified for _each table_ that is joined using Theta-Join in the query plan. If the query plan contains a Theta-Join from previously Theta-Joined tables, their estimated cardinality must be specified as well. This cardinality is used to generate the mapping described in [1] and achieve a good load balancing (details provided in the next section). Nevertheless, wrong values do not have significant impact on performance. If no estimate is available, it is better to underestimate the cardinality of a relation.

Cardinality are specified with the following format :
```bash
    TABLENAME_CARD <cardinality>
```
In our example, we have to specify the estimated cardinality for LINEITEM and ORDERS :
```bash
    ORDERS_CARD 10000
    LINEITEM_CARD 10000
```
_If we wanted to use the result of this join in a second Theta-Join, we would specify the cardinality the following way :_
```bash
    LINEITEM_ORDERS_CARD 100
```

We now present the corresponding Java query plan using `ThetaJoinComponent` :
```java
	ProjectOperator projectionLineitem = new ProjectOperator(0, 5);
	DataSourceComponent relationLineitem = new DataSourceComponent("LINEITEM", conf)
				.add(projectionLineitem);
	
	ProjectOperator projectionOrders = new ProjectOperator(0, 3);	
	DataSourceComponent relationOrders = new DataSourceComponent("ORDERS", conf)
				.add(projectionOrders);
		
	// 10*LINEITEM.EXTENDEDPRICE < ORDERS.TOTALPRICE
	//-----------------------------------------------
	
	ValueSpecification value10 = new ValueSpecification(_doubleType, 10);
	ColumnReference colLineitemsInequality = new ColumnReference(_doubleType, 1);
	Multiplication mult = new Multiplication(value10, colLineitemsInequality);
	ColumnReference colOrdersInequality = new ColumnReference(_doubleType, 1);
	ComparisonPredicate inequalityPredicate = new ComparisonPredicate(
                                                      ComparisonPredicate.LESS_OP,
                                                      mult, colOrdersInequality);
		
	// SUM(LINEITEM.EXTENDEDPRICE)
	//-----------------------------------------------
	
	AggregateOperator sumAgg =
			new AggregateSumOperator(new ColumnReference(_doubleType, 0), conf);
	
	// JOIN
	//-----------------------------------------------
	
	ThetaJoinComponent LINEITEMS_ORDERSjoin = new ThetaJoinComponent(
				relationLineitem,
				relationOrders,
				_queryPlan).setJoinPredicate(inequalityPredicate)
				           .addOperator(new ProjectionOperator(1))
				           .addOperator(sumAgg);
```
This example introduces the use of classes of packages `expressions` and `predicates`.
The `expressions` package provides multiple classes to represent the standard operations (addition, subtraction, multiplication) as well as `ValueSpecification` that is used to represent a constant.

##Theta-Join implementation

The implementation of Theta-Join is made of two main parts. The first part is the matrix mapping explained in the publication previously mentioned [2]. This mapping is computed at the beginning of the join and determines which tuples are sent to which bolts (at least one). The mapping, represented as a matrix, is split into regions, each of which corresponding to one bolt. Rows correspond to tuples of the first relation and columns to tuples of the second relation. Finding a good mapping is important in terms of performance. It directly influences the resulting level of load balancing of the system as well as the proportion of network and processing power usage. 
When a tuple from the first relation arrives to the join component, a row of the matrix is selected at random. Then, the tuple is sent to all the bolts responsible for the region covering the row. A good partitioning of the matrix is a partitioning in which all regions have almost the same area - since the area correspond to the amount of data to be processed, and the regions are as squared as possible - to keep network utilization reasonably low. The number of region would correspond to the number of bolts used for the theta-join.

<img style="float: center" align="middle" src="https://github.com/epfldata/squall/blob/master/logo/theta.jpg">

<!---
### IterativePartition

To compute the partitioning, the algorithm is iterative. The algorithm starts with a single region that covers the whole matrix. Then, while it remains enough bolts, the algorithm adds either a row or a column of regions, and balances area between them. The choice of adding a row or column is taken in such a way that it will make the regions the closer to squares. When the number of remaining bolts is no more sufficient to add neither a row or a column, the k remaining bolts are added to the first k first rows of regions, and then the balancing process is applied. The process consists of balancing area among rows proportionally to the number of regions they retain, then, in each row, the area is spread equally among regions.  

The second part is the join procedure that is executed at each bolt. It begins with an analysis of the join condition, namely a join predicate, represented by an instance of class implementing `predicates.Predicate`. This analysis allows the system to know whether indexes can be created, their types (Hash-Index or B+Tree) and on which columns. These indexes are an important optimization and contribute to the good performance of Squall in inequality joins. Once created, the indexes are update every time a new tuple arrives and are used to find tuples that should be joined with this arriving tuple. If no join condition was specified in the query plan, a cross-product is applied. The rest of the behavior is the same as the `components.JoinComponent` presented in [1].
--->
## References

[1] [Processing Theta-Join using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf)