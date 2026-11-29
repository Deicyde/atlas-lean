# Gumbel limit of the extinction time

For each $N \in \mathbb{N}$ let $\lambda_N, \mu_N \in \mathbb{R}$ and an initial state
$x_0(N) \in \{0, \dots, N\}$ be given. The SIS logistic chain with parameters $N$, $\lambda_N$,
$\mu_N$ is the continuous-time Markov chain on $\{0, \dots, N\}$ that jumps from $x$ to $x + 1$
at rate $\lambda_N x (1 - x/N)$ and from $x$ to $x - 1$ at rate $\mu_N x$. Assume:

- for every $N$ all these jump rates are nonnegative;
- there are $0 < c \le C$ such that $c \le \lambda_N \le C$ and $c \le \mu_N \le C$ for all
  sufficiently large $N$;
- $(\mu_N - \lambda_N) \sqrt{N} \to \infty$ as $N \to \infty$;
- $x_0(N) (\mu_N - \lambda_N) \to \infty$ as $N \to \infty$.

Let $T_N$ be the extinction time, the first time the chain started at $x_0(N)$ reaches $0$ (an
infinite value counts as $0$ in the expression below), and put

$$c_N = \log N + 2 \log(\mu_N - \lambda_N) - \log\Bigl(1 + \frac{(\mu_N - \lambda_N) N}{\lambda_N x_0(N)}\Bigr) - \log \mu_N - \log \lambda_N .$$

Then for every real $w$,

$$P\bigl((\mu_N - \lambda_N) T_N - c_N \le w\bigr) \to \exp(-e^{-w}) \quad (N \to \infty),$$

that is, $(\mu_N - \lambda_N) T_N - c_N$ converges in distribution to the standard Gumbel law.

## Sources

- Brightwell, House and Luczak (2018), Theorem 1.1.
