# Large outbreaks above threshold

For each $n \ge 1$ let $d^{(n)} = (d^{(n)}_1, \dots, d^{(n)}_n)$ be a degree sequence on $n$
vertices and $x^{(n)}_0$ an initial state labelling each vertex susceptible, infective or
recovered. Write $n_S, n_I, n_R$ for the numbers of initially susceptible, infective and recovered
vertices, $n_{S,k}$ for the number of initially susceptible vertices of degree $k$, and
$D, D_S, D_I, D_R$ for the total degree of all vertices and of the initially susceptible,
infective and recovered vertices (all depending on $n$). Let $\beta, \rho, \alpha_S, \alpha_I,
\alpha_R, \lambda, \mu, \mu_S, \mu_I, \mu_R$ be real numbers and $p : \mathbb{N} \to \mathbb{R}$.
The [degree conditions](conditions.md) are, as $n \to \infty$:

- every total degree $D$ is even;
- (D1) $\alpha_S > 0$, $n_S/n \to \alpha_S$, $n_I/n \to \alpha_I$ and $n_R/n \to \alpha_R$;
- (D2) $p_k \ge 0$ for all $k$, $\sum_k p_k = 1$, $\sum_k k p_k = \lambda > 0$, and
  $n_{S,k}/n_S \to p_k$ for every $k$;
- (D3) $D_S/n_S \to \lambda$;
- (D4) $\mu > 0$, $D/n \to \mu$, $D_S/n \to \mu_S$, $D_I/n \to \mu_I$ and $D_R/n \to \mu_R$;
- (D5) the largest degree of an initially infective vertex (or $0$ if there is none), divided
  by $n$, tends to $0$;
- (D6) $p_1 > 0$, or $\rho > 0$, or $\mu_R > 0$.

Condition (G1) says that there is a constant $C$ with $\sum_i (d^{(n)}_i)^2 \le C n$ for every
$n$. Fix one of the two random graph models for all $n$: the configuration multigraph, or the
uniform simple graph, in which case also assume (G1). Probabilities below are
[epidemic probabilities](epidemic-prob.md) for the SIR epidemic with infection rate $\beta$ and
recovery rate $\rho$ on this random graph with degrees $d^{(n)}$, started from $x^{(n)}_0$; for
$t \ge 0$, $S_t$, $I_t$, $R_t$ are the numbers of susceptible, infective and recovered vertices
at time $t$, and $S_\infty = \inf_{t \ge 0} S_t$ is the final number of susceptibles. The
hypotheses $\beta > 0$ and $\rho \ge 0$ below make all the epidemic's rates nonnegative.

Define, for real $\theta$ (a divergent series counts as $0$),

$$v_S(\theta) = \alpha_S \sum_k p_k \theta^k, \qquad h_S(\theta) = \alpha_S \sum_k k p_k \theta^k,$$

$$h_I(\theta) = \mu \theta^2 - h_S(\theta) - \mu_R \theta - \frac{\mu \rho}{\beta}\, \theta (1 - \theta).$$

Let

$$R_0 = \frac{\beta}{\rho + \beta} \cdot \frac{\alpha_S}{\mu} \sum_k (k - 1) k\, p_k \in [0, \infty],$$

which is $\infty$ exactly when the series diverges.

Assume the degree conditions with $\alpha_I = 0$ and $\mu_I = 0$, that $\beta > 0$ and
$\rho \ge 0$, and that for every $n \ge 1$ some initially infective vertex has positive degree.
If $R_0 > 1$ (this includes $R_0 = \infty$), then there is $\theta_\infty \in (0, 1)$ such that

- $h_I(\theta_\infty) = 0$, and $\theta_\infty$ is the only zero of $h_I$ in $(0, 1)$;
- $h_I > 0$ on $(\theta_\infty, 1)$ and $h_I < 0$ on $(0, \theta_\infty)$;
- for every $s_0$ with $v_S(\theta_\infty) < s_0 < v_S(1)$ there is $c > 0$ such that, for all
  sufficiently large $n$, the probability that $S_t \le n s_0$ at some time $t > 0$ (a large
  outbreak) is at least $c$.

## Sources

- Janson, Luczak and Windridge (2014), Theorems 2.9 and 2.10.
