The following operators are supported: Selection, Projection, Distinct, Aggregation (Sum, Count and Average) and Join. All the operators have the
expected semantics. Selection and Projection work “on-the-fly”, as soon as a
tuple arrives it is processed. Distinct and Aggregation operators need to store a
state that is constantly updated. Each operator can be executed on a separate
logical component, but inside a single logical component we can also pipeline
the output of one operator to the input of another. The class ChainOperator 
is responsible for this. The Join operator supports arbitrary equijoins and it
works as follows: tuples with the same key have to be processed within a single
node. Thus, it is guaranteed that the Join operator nodes will not have to communicate in order to produce the result. When a tuple arrives on a node, it is
appended to the materialization of the corresponding relation and joined with
the materialization of the opposite relation. For equijoins, it is quite efficient,
since materializations are stored as hash tables containing join condition value
as the key. This algorithm is essentially a version of Hash Ripple Join([2])
executing concurrently at multiple nodes. Our version of Hash Ripple Join provide a correct result for tuples seen so far (tuples which fully propagated). In
contrast to its traditional counterpart, our version does not do sampling of the
input tuples, yet it processes them as they arrive.

