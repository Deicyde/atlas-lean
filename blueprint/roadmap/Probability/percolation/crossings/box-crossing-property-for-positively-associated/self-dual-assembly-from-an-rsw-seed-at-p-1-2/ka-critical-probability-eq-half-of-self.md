# Critical probability one half from an RSW seed and translation invariance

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

Let $R : \Omega \to \Omega$ be a map and $(B_n)_{n \in \mathbb{N}}$ a sequence of subsets of
$\Omega$. Assume:

1. ([RSW seed](ka-self-dual-box-seed.md)) there is $c > 0$ such that for every $n \in \mathbb{N}$
   the $\mathbb{P}_{1/2}$-probabilities of an open left-right crossing of $[0, 2n] \times [0, n]$
   and of an open bottom-top crossing of $[0, n] \times [0, 2n]$ are both at least $c$;
2. ([translation invariance](ka-crossing-translation-invariant.md)) for all
   $\tau \in \mathbb{Z}^2$ and $a, b \in \mathbb{Z}$, the $\mathbb{P}_{1/2}$-probability of an
   open left-right crossing of $\tau + [0, a] \times [0, b]$ equals that of
   $[0, a] \times [0, b]$, and the same holds for bottom-top crossings;
3. if $\mathbb{P}_{1/2}$ has the
   [box-crossing property](../positive-association-translates-of-crossing-even/box-crossing-property.md)
   with aspect ratio $2$, then $\theta(1/2) = 0$;
4. every $B_n$ is measurable;
5. $R$ is measurable and preserves $\mathbb{P}_{1/2}$;
6. for every $n$, the complement of $B_n$ is $\{\omega : R(D\omega) \in B_n\}$;
7. for every $p \in [0, 1]$ with $p < p_c$, $\mathbb{P}_p(B_n) \to 0$ as $n \to \infty$.

Then $p_c = 1/2$.

Hypotheses 1 and 2 give the box-crossing property of $\mathbb{P}_{1/2}$ with aspect ratio $2$,
and the rest is the [self-dual assembly](../self-dual-assembly-for-the-critical-probability/critical-probability-eq-half-of-self-dua.md)
with that aspect ratio. Hypothesis 2 holds for $\mathbb{P}_{1/2}$
([proved here](ka-crossing-translation-invariant-half-m.md)), so the
[variant without it](ka-critical-probability-eq-half-of-self-2.md) has the same conclusion. The
other hypotheses are assumed.
