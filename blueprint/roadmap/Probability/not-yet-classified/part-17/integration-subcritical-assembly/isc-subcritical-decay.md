# Exponential decay from the differential inequality below the threshold

Let $f_n, f'_n : \mathbb{R} \to \mathbb{R}$ for $n \in \mathbb{N} = \{0, 1, 2, \dots\}$, and write
$\Sigma_n(x) = \sum_{k=0}^{n-1} f_k(x)$ for the [partial sums](sig.md). Let $\alpha, \delta,
\beta, M$ be real numbers and $N \in \mathbb{N}$ with $\delta > 0$, $0 < \alpha \le 1$, $M \ge 0$
and $N \ge 1$, and put $I = [\beta - 2\delta, \beta]$. Assume:

1. for every $n$ and every $x \in I$, $f_n$ is differentiable at $x$ with derivative $f'_n(x)$;
2. $0 \le f_n(x) \le M$ for every $n$ and every $x \in I$;
3. every $f_k$ is nondecreasing on $I$;
4. $\Sigma_n(x) > 0$ for every $n \ge 1$ and every $x \in I$;
5. the differential inequality $\dfrac{n}{\Sigma_n(x)}\, f_n(x) \le f'_n(x)$ holds for every
   $n \ge 1$ and every $x \in I$;
6. $\Sigma_n(\beta) \le n^{1 - \alpha}$ for every $n \ge N$.

Then there is $Q > 0$ such that for every $n \ge 1$

$$f_n(\beta - 2\delta) \le M\, e^{-n\delta/Q}.$$

Hypotheses 5 and 6 are assumed, not derived.
