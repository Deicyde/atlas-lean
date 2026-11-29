# Local asymptotic stability from the complex-balanced results

Fix finite sets $S$ of species and $R$ of reactions. For a reaction network $N$ on $S$ and $R$ and
rate constants $k : R \to \mathbb{R}$, write $f_{N,k}$ for the [mass-action vector
field](../../../Dynamics/smooth-dynamics/mass-action-field.md) on $\mathbb{R}^S$ and $\Sigma_N$ for
the [stoichiometric subspace](../../../Dynamics/smooth-dynamics/stoichiometric-subspace.md).
Distances on $\mathbb{R}^S$ are sup-norm distances. A state $x$ is positive if all its coordinates
are positive, and a positive equilibrium is a positive state $x^*$ with $f_{N,k}(x^*) = 0$. A forward
solution is a map $x : \mathbb{R} \to \mathbb{R}^S$ that is differentiable at every $t \ge 0$ with
$x'(t) = f_{N,k}(x(t))$.

Assume the following three statements for every network $N$ on $S$ and $R$, all rate constants
$k$ with $k_r > 0$ for every reaction $r$, every positive state $c^*$ that is
[complex balanced](../../systems-biology/reaction-network-structure/complex-balancing-and-the-deficiency-zero-theore/is-complex-balanced.md)
for $N$ and $k$, and every positive equilibrium $x^*$ of $f_{N,k}$:

1. there is $\eta > 0$ such that every state $z$ with $z - x^* \in \Sigma_N$ and
   $\|z - x^*\| < \eta$ is the value at $t = 0$ of a forward solution;
2. for every $\varepsilon > 0$ there is $\eta > 0$ such that every forward solution $x$ with
   $x(0) - x^* \in \Sigma_N$ and $\|x(0) - x^*\| < \eta$ satisfies $\|x(t) - x^*\| < \varepsilon$
   for all $t \ge 0$;
3. there is $\eta > 0$ such that every forward solution $x$ with $x(0) - x^* \in \Sigma_N$ and
   $\|x(0) - x^*\| < \eta$ converges to $x^*$ as $t \to \infty$.

Let $N$ be a [weakly reversible](../../../Dynamics/smooth-dynamics/is-weakly-reversible.md)
network of [deficiency](../../../Dynamics/smooth-dynamics/deficiency.md) zero, let $k_r > 0$ for
every reaction $r$, and let $x_0$ be a positive state. Then the stoichiometric compatibility class
$x_0 + \Sigma_N$ contains exactly one positive equilibrium of $f_{N,k}$, and every positive
equilibrium $x^*$ in that class has properties 1, 2 and 3 for $N$ and $k$.

For the version without the three assumptions, see the [unconditional form](local-asymptotic-stability.md).
