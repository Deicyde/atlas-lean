# Chatterjee–Durrett theorem

Let $p : \mathbb{N} \to \mathbb{R}$ be a degree law: $p_k \ge 0$ for every $k$ and
$\sum_k p_k = 1$. Assume $p_0 = p_1 = p_2 = 0$ (every degree is at least $3$), and that there are
real numbers $C > 0$ and $\alpha > 3$ with

$$\frac{p_k}{C k^{-\alpha}} \to 1 \quad (k \to \infty).$$

Let $\lambda > 0$. For $n \in \mathbb{N}$, $t \ge 0$ and $q \in \mathbb{R}$, write $P_n(t, q)$
for the [annealed probability](annealed-prob.md) that at time $t$ at least $q n$ vertices are
infected, over the Newman–Strogatz–Watts random simple graph on $n$ vertices with degree law $p$
and the contact process on it with infection rate $\lambda$ and recovery rate $1$, started from
all vertices infected. Then there is $q > 0$ such that for every $\delta > 0$ and every
$\varepsilon > 0$, for all sufficiently large $n$ and every time $t$ with
$0 \le t \le \exp(n^{1 - \delta})$,

$$P_n(t, q) \ge 1 - \varepsilon.$$

## Sources

- Chatterjee and Durrett (2009), Theorem 1.
