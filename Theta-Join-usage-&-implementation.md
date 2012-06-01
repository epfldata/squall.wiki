_Prerequisite_ : the content of this page is a continuation of [Manually writing Squall query plans](https://github.com/epfldata/squall/wiki/Manually%20writing%20Squall%20query%20plans) and is based on the concepts detailed in it. Theta-Join concepts are presented in the publication from A. Okcan and M. Riedewald [Processing Theta-Join using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf) [1] and quickly described in our [Squall overview](https://github.com/epfldata/squall/wiki/A%20high-level%20overview).

This section is divided into two parts. The first part describes how query plans using Theta-Join can be written, more specifically how join conditions are specified, as it is the main difference compared to the standard hash-join. The second part provides explanation on how Theta-Join is implemented in Squall.

##Theta-Join query plans

Query plans using Theta-Join are specified in a similar way than the one presented in [Manually writing Squall query plans](https://github.com/epfldata/squall/wiki/Manually%20writing%20Squall%20query%20plans) [1]. There is however a important difference when specifying the join component. A specific Theta-Join component class is available : `stormComponents.ThetaJoinComponent`.

Let's take a example query, based on [TPC-H](http://www.tpc.org/tpch/) schemas :

    SELECT SUM(LINEITEM.EXTENDEDPRICE)
    FROM LINEITEM, ORDERS
    WHERE LINEITEM.ORDERKEY = ORDERS.ORDERKEY AND 10*LINEITEM.EXTENDEDPRICE < ORDERS.TOTALPRICE


The join condition is a conjunction of an equality and a comparison. This is typically a condition that can be handled by Theta-Join efficiently.

The configurations files described in [1] can be used the same way but need a small addition. An estimated cardinality must be specified for _each table_ that is joined using Theta-Join in the query plan. If the query plan contains a Theta-Join from previously Theta-Joined tables, their estimated cardinality must be specified as well. This cardinality is used to generate the mapping described in [2] and achieve a good load balancing (details provided in the next section). Nevertheless, wrong values do not have significant impact on performance. If no estimate is available, it is better to underestimate the cardinality of a relation.

Cardinality are specified with the following format :

    TABLENAME_CARD <cardinality>

In our example, we have to specify the estimated cardinality for LINEITEM and ORDERS :

    ORDERS_CARD 10000
    LINEITEM_CARD 10000

_If we wanted to use the result of this join in a second Theta-Join, we would specify the cardinality the following way :_

    LINEITEM_ORDERS_CARD 100


We now present the corresponding Java query plan using `ThetaJoinComponent` :

	ProjectionOperator projectionLineitem = new ProjectionOperator(new int[] { 0, 5 });
	
	DataSourceComponent relationLineitem = new DataSourceComponent(
				"LINEITEM", dataPath + "lineitem" + extension,
				TPCH_Schema.lineitem, _queryPlan)
				.setProjection(projectionLineitem);
	
	// -------------------------------------------------------------------------------------
	
	ProjectionOperator projectionOrders = new ProjectionOperator(new int[] { 0, 3 });
	
	DataSourceComponent relationOrders = new DataSourceComponent(
				"ORDERS", dataPath + "orders" + extension,
				TPCH_Schema.orders, _queryPlan)
				.setProjection(projectionOrders);
	
	
	
	// LINEITEM.ORDERKEY = ORDERS.ORDERKEY
	//-------------------------------------------------------------------------------------
	
	ColumnReference colLineitemEquality = new ColumnReference(_doubleConv, 0);
	ColumnReference colOrdersEquality = new ColumnReference(_doubleConv, 0);
	
	ComparisonPredicate equalityPredicate = new ComparisonPredicate(
				ComparisonPredicate.EQUAL_OP, colLineitemEquality, colOrdersEquality);
	
	
	// 10*LINEITEM.EXTENDEDPRICE < ORDERS.TOTALPRICE
	//-------------------------------------------------------------------------------------
	
	ValueSpecification value10 = new ValueSpecification(_doubleConv,10);
	ColumnReference colLineitemsInequality = new ColumnReference(_doubleConv, 1);
	Multiplication mult = new Multiplication(_doubleConv, value10, colLineitemsInequality);
	ColumnReference colOrdersInequality = new ColumnReference(_doubleConv, 1);
	ComparisonPredicate inequalityPredicate = new ComparisonPredicate(ComparisonPredicate.LESS_OP, mult, colOrdersInequality);
	
	
	// LINEITEM.ORDERKEY = ORDERS.ORDERKEY AND 10*LINEITEM.EXTENDEDPRICE < ORDERS.TOTALPRICE
	//-------------------------------------------------------------------------------------
	
	AndPredicate overallJoinPredicate = new AndPredicate(equalityPredicate, inequalityPredicate);
	
	
	// SUM(LINEITEM.EXTENDEDPRICE)
	//-------------------------------------------------------------------------------------
	
	AggregateOperator sumAgg =
			new AggregateSumOperator(_doubleConv, new ColumnReference(_doubleConv, 0), conf);
	
	
	// JOIN
	//-------------------------------------------------------------------------------------
	
	ThetaJoinComponent LINEITEMS_ORDERSjoin = new ThetaJoinComponent(
				relationLineitem,
				relationOrders,
				_queryPlan)
				.setJoinPredicate(overallJoinPredicate)
				.setProjection(new ProjectionOperator(new int[]{1}))
				.setAggregation(sumAgg);

This example introduces the use of classes of packages `expressions` and `predicates`.
The `expressions` package provides multiple classes to represent the standard operations (addition, substraction, multiplication) as well as `ValueSpecification` that is used to represent a constant.

### Important note
***
**The current version presents some limitations : assumptions are made on the use of `expressions.ColumnReference` in combinations with the `predicates`.**

  1. **At most two `ColumnReference` can be specified in each predicate.**
  2. **`ColumnReference` must be given to the predicates constructors in the correct order (left table then right table).**

These limitations will be corrected in future versions.


##Theta-Join implementation

The implementation of Theta-Join is made of two main parts. The first part is the matrix mapping explained in the publication previously mentioned [2]. This mapping is computed at the beginning of the join and determines which tuples are sent to which bolts (at least one). The mapping, represented as a matrix, is split into regions, each of which corresponding to one bolt. Rows correspond to tuples of the first relation and columns to tuples of the second relation. Finding a good mapping is important in terms of performance. It directly influences the resulting level of load balancing of the system as well as the proportion of network and processing power usage. 
When a tuple from the first relation arrives to the join component, a row of the matrix is selected at random. Then, the tuple is sent to all the bolts responsible for the region covering the row. A good partitioning of the matrix is a partitioning in which all regions have almost the same area - since the area correspond to the amount of data to be processed, and the regions are as squared as possible - to keep network utilisation reasonably low. The number of region would correspond to the number of bolts used for the theta-join.

//PART ON OPTIMALPARTITION
### IterativePartition

To compute the partitioning, the algorithm is iterative. The algorithm starts with a single region that covers the whole matrix. Then, while it remains enough bolts, the algorithm adds either a row or a column of regions, and balances area between them. The choice of adding a row or column is taken in such a way that it will make the regions the closer to squares. When the number of remaining bolts is no more sufficient to add neither a row or a column, the k remaining bolts are added to the first k first rows of regions, and then the balancing process is applied. The process consists of balancing area among rows proportionnally to the number of regions they retains, then, in each row, the area is spread equally among regions.  

The second part is the join procedure that is executed at each bolt. It begins with an analysis of the join condition, namely a join predicate, represented by an instance of class implementing `predicates.Predicate`. This analysis allows the system to know whether indexes can be created, their types (Hash-Index or B+Tree) and on which columns. These indexes are an important optimization and contribute to the good performance of Squall in inequality joins. Once created, the indexes are update every time a new tuple arrives and are used to find tuples that should be joined with this arriving tuple. If no join condition was specified in the query plan, a cross-product is applied. The rest of the behavior is the same as the `components.JoinComponent` presented in [1].

## References

[1] [Processing Theta-Join using MapReduce](http://www.ccs.neu.edu/home/mirek/papers/2011-SIGMOD-ParallelJoins.pdf)