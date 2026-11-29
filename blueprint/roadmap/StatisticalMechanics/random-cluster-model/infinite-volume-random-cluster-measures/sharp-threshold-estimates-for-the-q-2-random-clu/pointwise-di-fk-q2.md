# Russo-type differential inequality for the random-cluster model at q = 2

Let $G$ be a finite simple graph. For $0 < p < 1$ and $q > 0$ let $\phi_{p,q}$ be the
random-cluster measure on $G$: a configuration $\omega$ assigns open ($1$) or closed ($0$) to every
unordered pair of vertices, the states of the edges of $G$ have law proportional to
$\prod_{e \in E(G)} p^{\omega(e)} (1 - p)^{1 - \omega(e)}\, q^{k(\omega)}$, where $k(\omega)$ is
the number of open clusters (isolated vertices included), and the states of the other pairs are
independent fair coins. For an event $A$ write $\theta(p) = \phi_{p,2}(A)$, and write
$\mathrm{Cov}_p$ for covariance under $\phi_{p,2}$.

Let $n \ge 1$, $0 < p < 1$, and $c_0, D, \kappa > 0$. If

$$n\, c_0\, \theta(p)\bigl(1 - \theta(p)\bigr) \le D \sum_{e \in E(G)} \mathrm{Cov}_p\bigl(\mathbf{1}_A, \omega(e)\bigr)$$

and $\theta(p) \le 1 - \kappa$, then the derivative of $\theta$ at $p$ satisfies

$$\frac{4 n c_0 \kappa}{D}\, \theta(p) \le \theta'(p).$$
