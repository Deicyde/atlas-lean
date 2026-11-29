# Contraction of an extremal ray

Let $k$ be an algebraically closed field of characteristic zero and $X$ an integral
$k$-scheme that is proper, projective (it has a closed immersion over $k$ into some
projective space $\mathbb{P}^N_k$) and smooth of relative dimension $n$ over $k$. Let $K$ be
a line bundle on $X$ together with Serre duality isomorphisms
$\mathrm{Hom}(F, K) \cong \mathrm{Hom}_k(H^n(X, F), k)$ for every vector bundle $F$ of finite rank
on $X$, natural in $F$; that is, $K$ is a
canonical line bundle in the sense of Serre duality.

A curve on $X$ is a morphism $C \to X$ over $k$ from an integral $k$-scheme $C$ that is proper
over $k$ of dimension one (possibly singular). For a line bundle $L$ on $X$, its degree on $C$ is
$L \cdot C = \chi(L|_C) - \chi(\mathcal{O}_C)$, where $L|_C$ is the pullback of $L$ to $C$.

Let $N_1(X)$ be the real vector space spanned by the functions $L \mapsto L \cdot C$ on line
bundles, for the curves $C$ on $X$, with the topology of pointwise convergence; write $[C]$ for
the function of $C$ and $v \cdot L = v(L)$ for $v \in N_1(X)$. The Mori cone
$\overline{NE}(X) \subseteq N_1(X)$ is the closure of the set of combinations
$\sum_i a_i [C_i]$ with all $a_i \ge 0$. A class $v$ spans an extremal ray if $v \ne 0$,
$v \in \overline{NE}(X)$, and whenever $x, y \in \overline{NE}(X)$ with
$x + y \in \mathbb{R}_{\ge 0} v$, both $x$ and $y$ lie in $\mathbb{R}_{\ge 0} v$.

Let $v \in N_1(X)$ span an extremal ray with $v \cdot K < 0$. The construction gives a contraction
of $v$: an integral $k$-scheme $Y$ that is proper and projective over $k$ and normal (every local
ring is integrally closed), together with a morphism $f : X \to Y$ over $k$ such that

- $f$ is proper with geometrically connected fibres;
- the natural map $\mathcal{O}_Y \to f_* \mathcal{O}_X$ is an isomorphism;
- $f$ is locally projective: every point of $Y$ has an affine open neighbourhood $U$ such that
  $f^{-1}(U) \to U$ factors as a closed immersion into some $\mathbb{P}^N_k \times_k U$
  followed by the projection;
- for every curve $C$ on $X$, $f$ maps $C$ to a single point if and only if
  $[C] \in \mathbb{R}_{\ge 0} v$.
