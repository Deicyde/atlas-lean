# Vanishing of the q = 2 percolation probability below the critical point, conditional form

Fix $d \in \mathbb{N}$. For $N \in \mathbb{N}$ let $\Lambda_N = [-N, N]^d \cap \mathbb{Z}^d$ with its
nearest-neighbour edges, and for $0 < p < 1$ let $\phi_{N,p}$ be the free random-cluster measure
with cluster weight $q = 2$ on $\Lambda_N$: a configuration assigns open or closed to every
unordered pair of sites of $\Lambda_N$, the edge states have law proportional to
$\prod_e p^{\omega(e)} (1 - p)^{1 - \omega(e)}\, 2^{k(\omega)}$ with $k(\omega)$ the number of
open clusters, and the other pairs are independent fair coins. Write $\mathrm{Cov}_{N,p}$ for
covariance under $\phi_{N,p}$. Let
[$\theta(p)$](../../critical-point-of-the-random-cluster-model/the-critical-point-of-the-random-cluster-model/fk-theta.md)
be the probability that the origin lies in an infinite open cluster under the
[wired infinite-volume measure](../finite-and-infinite-volume-fk-measures-on-d/wired-infinite-volume.md)
with $q = 2$ (a chosen weak limit of a subsequence of the wired box measures), and let
[$p_c = \sup\{p \in (0, 1) : \theta(p) = 0\}$](../../critical-point-of-the-random-cluster-model/the-critical-point-of-the-random-cluster-model/fk-pc.md),
with $\sup \emptyset = 0$.

Let $c_0, D, \kappa > 0$ and $0 < a < b < 1$, and let $A_N$ be an event on $\Lambda_N$ for each
$N$. Write $\theta_N(p) = \phi_{N,p}(A_N)$. Assume:

1. for every $N \ge 1$ and every $p \in [a, b]$, the function $\theta_N$ is differentiable at $p$,

   $$N c_0\, \theta_N(p)\bigl(1 - \theta_N(p)\bigr) \le D \sum_{e} \mathrm{Cov}_{N,p}\bigl(\mathbf{1}_{A_N}, \omega(e)\bigr),$$

   the sum running over the edges $e$ of $\Lambda_N$, and $\theta_N(p) \le 1 - \kappa$;
2. for every $p \in (0, 1)$ with $p \le p_c$: if
   $\theta_N(a) \le \exp\bigl(-4 N c_0 \kappa (b - a)/D\bigr)$ for every $N \ge 1$, then
   $\theta(p) = 0$.

Then $\theta(p) = 0$ for every $p \in (0, 1)$ with $p \le p_c$.
