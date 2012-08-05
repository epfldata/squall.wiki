Squall is mainly concerned with aggregation queries. It supports a subset of SQL, but it also supports some features which are outside SQL Standard:

* Specifying GROUP BY (for example in an aggregation) is possible not only by column, but also as a Projection over a tuple
* DISTINCT can operate on multiple fields

Regarding UDFs, we have YearFromDate pre-built. For the others, the source code needs to be changed.

# Ongoing work
* a secondary storage extension
* API for exposing the results in an online fashion (currently, the results are updated as a tuple arrives, but only the final result is written to a file)

# Limitations

* The query optimizer does not recognize Oracle SQL syntax (in which the TPCH queries are originally written), rather it supports only ANSI SQL syntax.

* Nested queries are currently not supported.

* SQL syntax. Currently, we do not recognize the following clauses: IN, BETWEEN, LIKE, EXISTS, HAVING, CASE, WHEN, CONCAT, MATCHES. Some of these can be rewritten using already implemented clauses. For example, `R.A BETWEEN 10 AND 20` can be transformed to `(R.A >= 10) AND (R.A <=20)`.

* For join conditions, column references has to be on different sides of an equation. For example, the join condition `R.A + S.B = 4` it's not supported. Thus, a user has to rewrite it to `R.A = 4 - S.B` form.

* OR expression cannot exist within JOIN condition.

## References

[1] Alper Okcan and Mirek Riedewald. 2011. Processing theta-joins using MapReduce. In Proceedings of the 2011 international conference on Management of data (SIGMOD '11). ACM, New York, NY, USA, 949-960. 