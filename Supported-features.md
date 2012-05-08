Distinguish where and joinCondition without JoinConverter project.

Possibility outside SQL Standard:
1) group by not only by column, but also by ValueExpression
2) Distinct on multiple fields (MySQL supports that as well)
3) Join condition R.A + S.B =4 it's not supported . it has to be transformed manuallyl.

User functions. We provide some of them, but you have to write more for your SQL queries.

Does not work: IN, BETWEEN, LIKE, EXISTS, HAVING (not possible to implement since we have to have selection after aggregation, AggIf+ some kind of revoke), CASE, WHEN (TPCH3, TPCH8), CONCAT, MATCHES.

### Ongoing work
* cost-based optimized
* secondary storage extension (just checked in, needs to be documented)
* Theta Join (reference needed)
* API for reading results