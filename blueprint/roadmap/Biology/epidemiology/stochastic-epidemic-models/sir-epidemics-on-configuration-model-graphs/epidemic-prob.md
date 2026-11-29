# Epidemic probability on a random graph with given degrees

Let $n \in \mathbb{N}$ and let $d = (d_1, \dots, d_n)$ be a sequence of natural numbers. Give
vertex $i$ exactly $d_i$ half-edges. A matching is a perfect matching of all the half-edges, that
is, an involution of the set of half-edges without fixed points. A matching determines a
multigraph on $\{1, \dots, n\}$: for vertices $i$ and $j$, let $M_{ij}$ be the number of
half-edges at $i$ matched to a half-edge at $j$. The matching gives a simple graph if
$M_{ii} = 0$ and $M_{ij} \le 1$ for all $i, j$ (no loops and no multiple edges).

Let $\beta, \rho \in \mathbb{R}$. The SIR epidemic on the multigraph of a matching is the
continuous-time Markov chain whose states assign to each vertex one of the labels susceptible,
infective or recovered, in which a susceptible vertex $i$ becomes infective at rate
$\beta \sum_j M_{ij}$, the sum running over the infective vertices $j$, and an infective vertex
recovers at rate $\rho$. Assume that for every matching all these rates are nonnegative.

Fix an initial state $x_0$ and a set $E$ of paths $t \mapsto x(t)$, $t \ge 0$. Call a matching
admissible if either we work with the configuration multigraph (every matching is admissible) or
we work with the uniform simple graph (exactly the matchings that give a simple graph are
admissible). The epidemic probability of $E$ is

$$\frac{1}{A} \sum_{\sigma \text{ admissible}} P_\sigma(\text{the epidemic path started from } x_0 \text{ lies in } E),$$

where $A$ is the number of admissible matchings and $P_\sigma$ is the law of the epidemic on the
multigraph of $\sigma$ (for an event that is not measurable, its outer measure). This is the
probability of $E$ when the matching is chosen uniformly at random among the admissible ones. When
no matching is admissible (an odd total degree, or the simple case with no matching that gives a
simple graph), $A = 0$, division by zero is taken to give $0$, and the epidemic probability is $0$
for every $E$.
