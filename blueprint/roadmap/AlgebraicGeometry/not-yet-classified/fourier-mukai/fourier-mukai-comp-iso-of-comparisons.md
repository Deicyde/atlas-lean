# Composition of Fourier–Mukai functors from comparison isomorphisms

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

Let $Z \to S$ be a third morphism and $T = (X \times_S Y) \times_S Z$, with projections
$\mathrm{pr}_{12} : T \to X \times_S Y$, $\mathrm{pr}_{13} : T \to X \times_S Z$ and
$\mathrm{pr}_{23} : T \to Y \times_S Z$; write $q_1, q_2$ for the projections of $X \times_S Z$ to
$X$ and $Z$, and $r_1, r_2$ for the projections of $Y \times_S Z$ to $Y$ and $Z$, so that
Fourier–Mukai functors $D(Y) \to D(Z)$ and $D(X) \to D(Z)$ use $r_1, r_2$ and $q_1, q_2$. Let
$K \in D(X \times_S Y)$ and $K' \in D(Y \times_S Z)$, put
$K \boxtimes K' = L\mathrm{pr}_{12}^* K \otimes^L L\mathrm{pr}_{23}^* K' \in D(T)$, and let
$K \star K' = R\mathrm{pr}_{13*}(K \boxtimes K')$ be the convolution kernel on $X \times_S Z$. Write
$D_{qc}$ for the full subcategory of complexes all of whose cohomology sheaves are quasi-coherent.

Assume that for every $M \in D_{qc}(X)$ the complexes $Lp_1^* M \otimes^L K$,
$L\mathrm{pr}_{12}^* Lp_1^* M \otimes^L L\mathrm{pr}_{12}^* K$ and $Lq_1^* M$ have quasi-coherent
cohomology, and that the following natural isomorphisms are given:

- base change: $Lr_1^* Rp_{2*} E \cong R\mathrm{pr}_{23*} L\mathrm{pr}_{12}^* E$ for
  $E \in D_{qc}(X \times_S Y)$;
- pullback of a tensor product:
  $L\mathrm{pr}_{12}^*(E \otimes^L K) \cong L\mathrm{pr}_{12}^* E \otimes^L L\mathrm{pr}_{12}^* K$
  for $E \in D(X \times_S Y)$;
- projection formula for $\mathrm{pr}_{23}$:
  $R\mathrm{pr}_{23*} F \otimes^L K' \cong R\mathrm{pr}_{23*}(F \otimes^L L\mathrm{pr}_{23}^* K')$
  for $F \in D_{qc}(T)$;
- associativity:
  $(F \otimes^L L\mathrm{pr}_{12}^* K) \otimes^L L\mathrm{pr}_{23}^* K' \cong F \otimes^L (K \boxtimes K')$
  for $F \in D(T)$;
- composition of pullbacks: $L\mathrm{pr}_{12}^* Lp_1^* \cong L\mathrm{pr}_{13}^* Lq_1^*$ as functors
  $D(X) \to D(T)$;
- composition of direct images: $Rr_{2*} R\mathrm{pr}_{23*} \cong Rq_{2*} R\mathrm{pr}_{13*}$ as
  functors $D(T) \to D(Z)$;
- projection formula for $\mathrm{pr}_{13}$:
  $R\mathrm{pr}_{13*}(L\mathrm{pr}_{13}^* G \otimes^L (K \boxtimes K')) \cong G \otimes^L (K \star K')$
  for $G \in D_{qc}(X \times_S Z)$.

The construction composes these into a natural isomorphism

$$\Phi_{K'} \circ \Phi_K \cong \Phi_{K \star K'}$$

of functors from $D_{qc}(X)$ to $D(Z)$.

## Sources

- Stacks, Tag 0FYS.
