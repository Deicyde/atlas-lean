# Forward characteristic bound for the magnetization along an exhaustion

Let $G$ be a simple graph on a countable vertex set $V$, and let $J$ assign a real number
$J_{xy} \ge 0$ to every unordered pair $\{x, y\}$ of vertices, with $J_{xy} = 0$ whenever $x$
and $y$ are not adjacent in $G$. Add a ghost vertex $g$ adjacent to every vertex of $V$. For
real $\beta, h$ and a vertex $x$, let $M_x(\beta, h)$ be the
[magnetization](../../../../Probability/percolation/sharpness/aizenman-barsky-inequality/abig-mag.md)
at $x$: the probability that $x$ is joined to $g$ by a path of open edges of this graph, under
independent bond percolation in which each pair $\{y, z\}$ of vertices of $V$ is open with
probability $1 - e^{-\beta J_{yz}}$ and each pair $\{y, g\}$ is open with probability
$1 - e^{-h}$ (a negative value is replaced by $0$).

Fix a vertex $o$, write $M = M_o$, and let $J_0 \ge 0$, $\beta \ge 0$ and $h > 0$. Let
$S_0, S_1, S_2, \dots$ be finite subsets of $V$, and write $y \sim x$ for adjacency in $G$.
Assume:

1. $o \in S_n$ for every $n$;
2. $S_0 \subseteq S_1 \subseteq S_2 \subseteq \cdots$, and every finite subset of $V$ is
   contained in some $S_n$;
3. for every $n$ and every $x \in S_n$, the
   [incident coupling](../../../../Probability/percolation/sharpness/aizenman-barsky-inequality/abcr-incident-coupling.md)
   of $x$ inside $S_n$ is at most $J_0$: $\sum_{y \in S_n,\ y \sim x} J_{xy} \le J_0$;
4. for all $b \ge 0$ and $t \ge 0$, every $n$ and every $x \in S_n$,
   $M_x(b, t) \le M(b, t)$.

Then for every $\varepsilon > 0$ there is $\delta > 0$ such that for every $t \in [0, \delta]$,

$$M(\beta + t, h) \le M\bigl(\beta,\ h + J_0\,(M(\beta, h) + \varepsilon)\,t\bigr).$$

Since the $S_n$ exhaust $V$, hypothesis 4 says that no vertex has larger magnetization than $o$;
it holds, for example, when all vertices have the same magnetization.
