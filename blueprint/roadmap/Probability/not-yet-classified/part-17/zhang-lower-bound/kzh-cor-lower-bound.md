# Conditional form of no percolation at one half

This is a conditional form of $\theta(1/2) = 0$ on $\mathbb{Z}^2$.

A configuration $\omega$ assigns to every unordered pair of points of $\mathbb{Z}^2$ the state
open ($1$) or closed ($0$); configurations are ordered pointwise, and an event is increasing if
it contains every configuration above one of its members. Let $\mathbb{P}$ be the
[Bernoulli bond percolation measure at $p = 1/2$](../../../percolation/crossings/box-crossing-property-for-positively-associated/self-dual-assembly-for-the-critical-probability/half-measure.md),
the product of fair coins, and let $\theta(1/2)$ be the $\mathbb{P}$-probability that the origin
lies in an infinite cluster of open nearest-neighbour edges. Let $r(a, b) = (-b, a)$ be the
quarter turn, acting on pairs pointwise, and let
$\omega^*(e) = 1 - \omega(r^{-1} e)$ be the [rotated dual configuration](../../../../GraphTheory/planar-graphs-and-minors/self-duality-of-the-square-lattice/dual-config.md).
Say that $\mathbb{P}$ has the
[box-crossing property with aspect ratio $2$](../../../percolation/crossings/box-crossing-property-for-positively-associated/positive-association-translates-of-crossing-even/box-crossing-property.md)
if for some $n_0$ the probabilities of an open left-right crossing of
$\tau + [0, 2n] \times [0, n]$ and of an open bottom-top crossing of
$\tau + [0, n] \times [0, 2n]$, over all $n \ge n_0$ and $\tau \in \mathbb{Z}^2$, have a positive
infimum.

Let $A_n$ and $B_n$, $n \in \mathbb{N}$, be measurable increasing events, and let $R$ be a
measurable map on configurations that preserves $\mathbb{P}$. Assume:

1. $\mathbb{P}$ is [positively associated](../../../percolation/crossings/box-crossing-property-for-positively-associated/positive-association-translates-of-crossing-even/positively-associated.md):
   $\mathbb{P}(A)\,\mathbb{P}(B) \le \mathbb{P}(A \cap B)$ for all measurable increasing events
   $A$ and $B$;
2. (self-duality) for every $n$, the complement of $A_n$ is $\{\omega : R(\omega^*) \in A_n\}$;
3. $\mathbb{P}(A_n) = \mathbb{P}(B_n)$ for every $n$;
4. if $\mathbb{P}$ has the box-crossing property with aspect ratio $2$ and $\theta(1/2) > 0$,
   then $\mathbb{P}(A_n \cup B_n) \to 1$ as $n \to \infty$.

Then, if $\mathbb{P}$ has the box-crossing property with aspect ratio $2$, $\theta(1/2) = 0$.
