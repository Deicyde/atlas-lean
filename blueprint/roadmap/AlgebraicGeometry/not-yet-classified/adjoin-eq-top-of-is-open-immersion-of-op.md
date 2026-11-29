# Chart coordinates generate the ring of a Grassmannian chart

Let $R$ be a commutative ring, $M$ an $R$-module and $k \in \mathbb{N}$. For a commutative
$R$-algebra $A$, let $G_k(A)$ be the set of $A$-submodules $N \subseteq A \otimes_R M$ whose
quotient $(A \otimes_R M)/N$ is a finitely generated projective $A$-module of constant rank $k$;
for $N \in G_k(A)$ write $[m]$ for the class of $m \in A \otimes_R M$ in this quotient. An
$R$-algebra map $\varphi : A \to B$ sends $N \in G_k(A)$ to its base change
$\varphi_* N \in G_k(B)$, the kernel of
$B \otimes_R M \to B \otimes_A \bigl((A \otimes_R M)/N\bigr)$.

Let $\mathrm{Gr}$ be a scheme with a morphism $\mathrm{Gr} \to \mathrm{Spec}\, R$ that represents
this functor, and let open subschemes $V_x \subseteq \mathrm{Gr}$, one for each
$x = (x_1, \dots, x_k) \in M^k$, be the charts. Precisely, assume:

- for every $R$-algebra $A$ there is a bijection $N \mapsto f_N$ from $G_k(A)$ to the morphisms
  $\mathrm{Spec}\, A \to \mathrm{Gr}$ over $\mathrm{Spec}\, R$;
- these bijections are natural: $f_{\varphi_* N} = f_N \circ \mathrm{Spec}(\varphi)$ for every
  $R$-algebra map $\varphi : A \to B$ and every $N \in G_k(A)$;
- for every $x \in M^k$, every $R$-algebra $A$ and every $N \in G_k(A)$, the image of $f_N$ lies
  in $V_x$ if and only if the map $A^k \to (A \otimes_R M)/N$,
  $v \mapsto \sum_i v_i [1 \otimes x_i]$, is bijective.

Let $(g_a)_{a \in I}$ be a family spanning $M$ as an $R$-module, let $x \in M^k$, let $S$ be an
$R$-algebra, and let $N \in G_k(S)$ be such that $f_N : \mathrm{Spec}\, S \to \mathrm{Gr}$ is an
open immersion with image $V_x$. Then $S$ is generated as an $R$-algebra by the chart coordinates
of the $g_a$: the entries $c_i$ of all $c \in S^k$ such that

$$\sum_{j=1}^{k} c_j\, [1 \otimes x_j] = [1 \otimes g_a]$$

for some $a \in I$.
