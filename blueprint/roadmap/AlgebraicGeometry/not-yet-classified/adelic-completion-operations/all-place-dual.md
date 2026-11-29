# Completed fibres of the dual line bundle at all places

Let $K$ be a field with an adelic structure: a measurable space of places $v$, for each place a
complete normed field $K_v$ with a ring map $K \to K_v$ of dense image (write $|a|_v$ for the
norm of the image of $a \in K$), and a nonzero measure on the places such that for every $a \in K^\times$ the function $v \mapsto \log |a|_v$ is integrable
and $\int \log |a|_v \, dv = 0$ (the product formula). Let $X$ be a $K$-scheme, $L$ a line bundle
on $X$, and $L^\vee$ an algebraic dual of $L$: a line bundle with a map
$\mathrm{ev} : L \otimes L^\vee \to \mathcal{O}_X$ such that, for every sheaf of modules $T$ on $X$,
$\phi \mapsto \mathrm{ev} \circ (1 \otimes \phi)$ is a bijection from maps $T \to L^\vee$ to maps
$L \otimes T \to \mathcal{O}_X$.

For a place $v$, let $X_v = X \times_K K_v$, and consider points $p$ of $X_v$ together with an
absolute value on the residue field $\kappa(p)$ extending the norm of $K_v$. Let
$\mathcal{H}(p)$ be the completion of $\kappa(p)$ for this absolute value, and for a line bundle
$M$ on $X$ let $M(p) = \mathcal{H}(p) \otimes_{\mathcal{O}_{X_v, p}} (M_v)_p$ be the completed fibre
at $p$ of the pullback $M_v$ of $M$ to $X_v$; a local section $s$ of $M$ over an open $U \subseteq X$
whose preimage contains $p$ has a value $s(p) \in M(p)$.

The construction gives, for every place $v$ and every such point $p$ of $X_v$, an
$\mathcal{H}(p)$-linear isomorphism

$$\Phi_p : L^\vee(p) \xrightarrow{\ \sim\ } \mathrm{Hom}_{\mathcal{H}(p)}\bigl(L(p), \mathcal{H}(p)\bigr)$$

such that for every open $U \subseteq X$ whose preimage in $X_v$ contains $p$ and all sections
$s$ of $L$ and $t$ of $L^\vee$ over $U$, $\Phi_p(t(p))(s(p))$ is the image in $\mathcal{H}(p)$ of
the value at $p$ of the regular function $\mathrm{ev}(s \otimes t)$.
