IN which form it has to be SQL.

List of Upcoming/future features. (API, cost based optimizer)
as well as theta join and storage

User functions.

Possibility outside SQL Standard:
1) group by not only by column, but also by ValueExpression
2) Distinct on multiple fields (MySQL supports that as well)
3) Join condition R.A + S.B =4 it's not supported . it has to be transformed manuallyl.

\subsection{TODO parser/optimizer}
\vspace{2mm}
These are high priority:
\begin{enumerate}
 \item DIVISION
 \item OR in where - select can be pushed up to all the source tables with OR including all the relevant fields.
 \item Distinguish where and joinCondition without JoinConverter project.
\end{enumerate}

These are low priority:
\begin{enumerate}
 \item Support for nested queries. extractLoopIndex + earlyProjection + getOutputSize -> Projection at the end (not for aggregation) and Aggregation, Distinct in the middle (nested).
 \item IN, BETWEEN, LIKE, EXISTS, HAVING (not possible to implement since we have to have selection after aggregation, AggIf+ some kind of revoke), CASE, WHEN (TPCH3, TPCH8), CONCAT, MATCHES.
 \item Non-aggregation query (in PlainSelect): DISTINCT (anyway it is grammar specific).
\end{enumerate}