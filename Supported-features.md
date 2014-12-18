Squall is mainly concerned with aggregation queries. It supports a wide range of SQL queries, including equi and non-equi joins, and it also supports some features which are outside SQL Standard:

* Specifying GROUP BY (for example in an aggregation) is possible not only by column, but also as a Projection over a tuple
* DISTINCT can operate on multiple fields

Squall recognizes ANSI SQL syntax. Regarding UDFs, we have YearFromDate pre-built. For the others, the source code needs to be changed.

## References

[1] Alper Okcan and Mirek Riedewald. 2011. Processing theta-joins using MapReduce. In Proceedings of the 2011 international conference on Management of data (SIGMOD '11). ACM, New York, NY, USA, 949-960.