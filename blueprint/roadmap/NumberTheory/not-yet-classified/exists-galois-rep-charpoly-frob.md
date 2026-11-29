# Galois representations attached to normalized eigenforms

Let $N \ge 1$ and $k$ be integers, let $\chi$ be a Dirichlet character modulo $N$ with complex
values, and let $f \in S_k(\Gamma_1(N))$ be a cusp form with $q$-expansion
$f = \sum_{n \ge 0} a_n(f)\, q^n$, $q = e^{2\pi i\tau}$. Suppose $f$ is a normalized eigenform with
nebentypus $\chi$, in the following sense:

- $a_1(f) = 1$;
- for every prime $p \nmid N$ and every $n \ge 0$,
  $a_{pn}(f) + \chi(p)\, p^{k-1}\, a_{n/p}(f) = a_p(f)\, a_n(f)$, where the term $a_{n/p}(f)$ is
  read as $0$ when $p \nmid n$;
- for every prime $q \mid N$ and every $n \ge 0$, $a_{qn}(f) = a_q(f)\, a_n(f)$;
- $f(\gamma\tau) = \chi(d)\,(c\tau + d)^k f(\tau)$ for every
  $\gamma = \left(\begin{smallmatrix} a & b \\ c & d \end{smallmatrix}\right) \in \Gamma_0(N)$ and
  every $\tau$ in the upper half-plane.

Let $K_f = \mathbb{Q}(a_n(f) : n \ge 0) \subseteq \mathbb{C}$, and assume that $K_f$ is a number
field. Let $\ell$ be a prime and $\lambda$ a maximal ideal of $\mathcal{O}_{K_f}$ containing
$\ell$, and let $K_{f,\lambda}$ be the completion of $K_f$ at $\lambda$. Write
$G_{\mathbb{Q}} = \operatorname{Gal}(\overline{\mathbb{Q}}/\mathbb{Q})$ with the Krull topology and
$\overline{\mathbb{Z}}$ for the integral closure of $\mathbb{Z}$ in $\overline{\mathbb{Q}}$. Then
there is a continuous homomorphism

$$\rho_{f,\lambda} \colon G_{\mathbb{Q}} \to \operatorname{GL}_2(K_{f,\lambda})$$

with the following properties.

1. It is irreducible: no line of $K_{f,\lambda}^2$ is stable under every $\rho_{f,\lambda}(\sigma)$.
2. For every prime $p \nmid \ell N$ and every maximal ideal $\mathfrak{p}$ of $\overline{\mathbb{Z}}$
   lying over $p$, $\rho_{f,\lambda}$ is trivial on the inertia group of $\mathfrak{p}$, the
   elements of $G_{\mathbb{Q}}$ acting trivially on $\overline{\mathbb{Z}}/\mathfrak{p}$.
3. For such $p$ and $\mathfrak{p}$, the numbers $a_p(f)$ and $\chi(p)\, p^{k-1}$ lie in $K_f$, and
   for every arithmetic Frobenius $\sigma$ at $\mathfrak{p}$ (every $\sigma \in G_{\mathbb{Q}}$ acting
   as $x \mapsto x^p$ on $\overline{\mathbb{Z}}/\mathfrak{p}$) the characteristic polynomial of
   $\rho_{f,\lambda}(\sigma)$ is

$$x^2 - a_p(f)\,x + \chi(p)\,p^{k-1}.$$

The statement has no hypothesis on the weight $k$.

## Sources

- Fred Diamond and Jerry Shurman, *A First Course in Modular Forms*, Graduate Texts in Mathematics 228, Springer (2005), [Theorem 9.6.5, p. 393](https://doi.org/10.1007/978-0-387-27226-9), with normalized eigenforms as in Definition 5.8.1 and Galois representations, unramifiedness and absolute Frobenius elements as in Section 9.3 (Definitions 9.3.2 and 9.3.3).
