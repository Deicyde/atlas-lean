# Critical probability one half from a self-dual assembly

A configuration is a map $\omega$ from the set of unordered pairs of points of $\mathbb{Z}^2$ to
$\{0, 1\}$; a pair is open when its value is $1$. Write $\Omega$ for the set of configurations,
with the product $\sigma$-algebra, and $\mathbb{P}_p$, for $p \in [0, 1]$, for the
[Bernoulli product measure](../../../../random-fields/bernoulli-product-measures-and-cylinder-events/bernoulli-product-measure.md)
under which the pairs are independent and each is open with probability $p$. Paths use
nearest-neighbour pairs of $\mathbb{Z}^2$ that are open. An open left-right crossing of a
rectangle is an open path inside the rectangle from a point of its left side to a point of its
right side; bottom-top crossings are defined in the same way. Let $\theta(p)$ be the
[percolation probability](../positive-association-translates-of-crossing-even/percolation-probability.md),
the $\mathbb{P}_p$-probability that the open cluster of the origin is infinite, and
$p_c = \sup\{p \in [0, 1] : \theta(p) = 0\}$ the
[critical probability](../positive-association-translates-of-crossing-even/critical-probability.md).
Let $r(a, b) = (-b, a)$ be the quarter-turn rotation of $\mathbb{Z}^2$ and $D : \Omega \to \Omega$
the [rotated dual configuration](../../../../../GraphTheory/planar-graphs-and-minors/self-duality-of-the-square-lattice/dual-config.md),
$(D\omega)(\{x, y\}) = 1 - \omega(\{r^{-1}x, r^{-1}y\})$.

Let $\rho$ be a real number, $R : \Omega \to \Omega$ a map and $(B_n)_{n \in \mathbb{N}}$ a
sequence of subsets of $\Omega$. Assume:

1. $\mathbb{P}_{1/2}$ has the
   [box-crossing property](../positive-association-translates-of-crossing-even/box-crossing-property.md)
   with aspect ratio $\rho$: $\rho > 1$, and for some $n_0$ the infimum, over all $n \ge n_0$
   and $\tau \in \mathbb{Z}^2$, of the $\mathbb{P}_{1/2}$-probabilities of an open left-right
   crossing of $\tau + [0, \lfloor \rho n \rfloor] \times [0, n]$ and of an open bottom-top
   crossing of $\tau + [0, n] \times [0, \lfloor \rho n \rfloor]$ is positive;
2. if $\mathbb{P}_{1/2}$ has the box-crossing property with aspect ratio $\rho$, then
   $\theta(1/2) = 0$;
3. every $B_n$ is measurable;
4. $R$ is measurable and preserves $\mathbb{P}_{1/2}$;
5. for every $n$, the complement of $B_n$ is $\{\omega : R(D\omega) \in B_n\}$;
6. for every $p \in [0, 1]$ with $p < p_c$, $\mathbb{P}_p(B_n) \to 0$ as $n \to \infty$.

Then $p_c = 1/2$.

Every hypothesis is assumed. What is proved is the rest: $\mathbb{P}_{1/2}$ is invariant under $D$,
so hypotheses 3 to 5 give $\mathbb{P}_{1/2}(B_n) = 1/2$ for every $n$; then $\theta(1/2) = 0$
gives $1/2 \le p_c$ and hypothesis 6 gives $p_c \le 1/2$. Hypothesis 1 is used only through
hypothesis 2.

See also a [conditional form of $p_c \le 1/2$](../../../../not-yet-classified/part-17/kesten-pc-le-half.md)
stated with an abstract crossing function.
