# Exponential decay from a Russo formula and a covariance bound

Let $E$ be a finite nonempty set. For $n \in \mathbb{N} = \{0, 1, 2, \dots\}$ let
$\theta_n, \theta'_n : \mathbb{R} \to \mathbb{R}$, and let $J : E \to \mathbb{R}$ and real numbers
$\mathrm{Cov}_n(x, e)$, $s_n(x)$ and $c_n(x)$ be given for $n \in \mathbb{N}$, $x \in \mathbb{R}$
and $e \in E$. Write $\Sigma_n(x) = \sum_{k=0}^{n-1} \theta_k(x)$ and
$w_e(x) = J_e / (e^{x J_e} - 1)$. Let $\alpha, \delta, \beta, M$ be real numbers and
$N \in \mathbb{N}$ with $\delta > 0$, $0 < \alpha \le 1$, $M \ge 0$ and $N \ge 1$, and put
$I = [\beta - 2\delta, \beta]$. Assume, for all $n$, all $x \in I$ and all $e \in E$ unless
stated otherwise:

1. $J_e > 0$ for every $e \in E$, and every $x \in I$ is positive;
2. $\theta_n$ is differentiable at $x$ with derivative $\theta'_n(x)$;
3. $0 \le \theta_n(x) \le M$ and $\theta_n(x) < 1$;
4. every $\theta_k$ is nondecreasing on $I$;
5. $\Sigma_n(x) > 0$ for $n \ge 1$, and $s_n(x) > 0$;
6. $\mathrm{Cov}_n(x, e) \ge 0$;
7. (derivative formula) $\theta'_n(x) = \sum_{e \in E} w_e(x)\, \mathrm{Cov}_n(x, e)$;
8. (covariance bound) $\dfrac{n}{4 s_n(x)}\, \theta_n(x)\bigl(1 - \theta_n(x)\bigr) \le
   \sum_{e \in E} \mathrm{Cov}_n(x, e)$;
9. (prefactor bound) $c_n(x) > 0$ and $c_n(x) \le w_e(x)$ for every $e$;
10. (normalization) $\Sigma_n(x)\, c_n(x)\bigl(1 - \theta_n(x)\bigr) = 4 s_n(x)$ for $n \ge 1$;
11. (subcritical case) $\Sigma_n(\beta) \le n^{1 - \alpha}$ for every $n \ge N$.

Then there is $Q > 0$ such that for every $n \ge 1$

$$\theta_n(\beta - 2\delta) \le M\, e^{-n\delta/Q}.$$

For $n \ge 1$ the normalization gives $s_n = \Sigma_n c_n (1 - \theta_n)/4$, so the covariance bound
says $\sum_e \mathrm{Cov}_n \ge n\theta_n / (c_n \Sigma_n)$.
