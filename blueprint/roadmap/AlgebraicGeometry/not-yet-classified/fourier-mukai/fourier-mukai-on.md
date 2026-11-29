# Restriction of a Fourier–Mukai functor to full subcategories

For a scheme $X$ let $D(X)$ be the unbounded derived category of $\mathcal{O}_X$-modules. Assume
that derived pullbacks, derived direct images and derived tensor products exist for all schemes:
for every morphism $f : X \to Y$, applying the pullback $f^*$ termwise to complexes and then
passing to $D(X)$ has a total left derived functor $Lf^* : D(Y) \to D(X)$, and applying $f_*$
termwise and passing to $D(Y)$ has a total right derived functor $Rf_* : D(X) \to D(Y)$; and for
every scheme $X$, the sheafified total tensor product of two complexes, passed to $D(X)$, has a
total left derived functor $\otimes^L$ in both variables. Let $S$ be a scheme and $X \to S$,
$Y \to S$ morphisms of schemes, with projections $p_1 : X \times_S Y \to X$ and
$p_2 : X \times_S Y \to Y$. For $K \in D(X \times_S Y)$, the Fourier–Mukai functor
$\Phi_K : D(X) \to D(Y)$ is

$$\Phi_K(M) = Rp_{2*}\bigl(Lp_1^* M \otimes^L K\bigr).$$

Let $P$ be a property of objects of $D(X)$ and $Q$ a property of objects of $D(Y)$, and assume
that $\Phi_K(M)$ satisfies $Q$ for every $M \in D(X)$ satisfying $P$. Then $\Phi_K$ restricts to a
functor from the full subcategory of $D(X)$ on the objects satisfying $P$ to the full subcategory
of $D(Y)$ on the objects satisfying $Q$, with the same values on objects and morphisms.

## Sources

- Stacks, Tag 0FYQ.
