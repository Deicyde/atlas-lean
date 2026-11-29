# Law of large numbers for the epidemic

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

Assume the degree conditions, $\beta > 0$, $\rho \ge 0$ and $\mu_I > 0$. Let
$\theta : [0, \infty) \to \mathbb{R}$ satisfy $\theta(0) = 1$ and

$$\theta'(t) = -\beta\, \theta(t)\, \frac{h_I(\theta(t))}{\mu\, \theta(t)^2} \quad (t \ge 0),$$

with the one-sided derivative at $t = 0$; let $\theta_\infty \in (0, 1)$ satisfy
$h_I(\theta_\infty) = 0$; and put

$$\hat I_t = e^{-\rho t} \alpha_I + \int_0^t e^{-\rho (t - s)}\, \frac{\beta\, h_I(\theta_s)\, h_S(\theta_s)}{\mu\, \theta_s^2}\, ds .$$

Let $X_{S,t}$ be the total degree of the vertices that are susceptible at time $t$. Then for
every $\varepsilon > 0$, as $n \to \infty$, the probability that for some $t \ge 0$ at least one of

$$\Bigl|\frac{S_t}{n} - v_S(\theta_t)\Bigr|, \quad \Bigl|\frac{I_t}{n} - \hat I_t\Bigr|, \quad \Bigl|\frac{R_t}{n} - \bigl(1 - v_S(\theta_t) - \hat I_t\bigr)\Bigr|, \quad \Bigl|\frac{X_{S,t}}{n} - h_S(\theta_t)\Bigr|$$

exceeds $\varepsilon$ tends to $0$, and the probability that
$|S_\infty/n - v_S(\theta_\infty)| > \varepsilon$ tends to $0$.

## Sources

- Janson, Luczak and Windridge (2014), Theorems 2.6 and 2.7.
