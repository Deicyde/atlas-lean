# Free and wired q = 2 limits, given ergodicity of the free limit

Let $d \ge 1$ and $0 < p < 1$, and take cluster weight $q = 2$. For $m \in \mathbb{N}$ let
$\Lambda_m = [-m, m]^d \cap \mathbb{Z}^d$ with its nearest-neighbour edges. Let $\phi^0_m$ be the
free random-cluster measure on $\Lambda_m$ and $\phi^1_m$ the wired one, in which the sites of
$\Lambda_m \setminus \Lambda_{m-1}$ are wired together when clusters are counted. Both are viewed
as probability measures on configurations of $\mathbb{Z}^d$ (an open or closed state for every
unordered pair of sites): pairs with an endpoint outside $\Lambda_m$ are closed, and pairs of
sites of $\Lambda_m$ that are not edges are independent fair coins. Let $\phi^0$ be the
[free infinite-volume measure](../finite-and-infinite-volume-fk-measures-on-d/free-infinite-volume.md)
and $\phi^1$ the
[wired infinite-volume measure](../finite-and-infinite-volume-fk-measures-on-d/wired-infinite-volume.md),
each a chosen weak limit of a subsequence of $(\phi^0_m)$, respectively $(\phi^1_m)$.

Translations of $\mathbb{Z}^d$ act on configurations by moving both endpoints of each pair. A
measure is translation invariant if every translation preserves it, and ergodic if it is
translation invariant and every measurable translation-invariant event has probability $0$ or $1$.
A box event is an event of the form $\{\omega : \omega|_{\Lambda_N} \in S\}$, where $N \in \mathbb{N}$,
$\omega|_{\Lambda_N}$ is the restriction of $\omega$ to pairs of sites of $\Lambda_N$, and $S$ is
an increasing set of such restricted configurations.

Assume that $\phi^0$ is ergodic. Then:

1. $\phi^0_m(F) \to \phi^0(F)$ and $\phi^1_m(F) \to \phi^1(F)$ as $m \to \infty$ for every box
   event $F$;
2. $\phi^0$ and $\phi^1$ are translation invariant;
3. $\phi^0$ and $\phi^1$ are ergodic;
4. $\phi^0(F) \le \phi^1(F)$ for every box event $F$.
