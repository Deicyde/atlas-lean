# Uniqueness of weak solutions of $\partial_t u = \partial_x(\kappa\, \partial_x u) + F$ on $(0, 1)$

Let $t_0 < t_1$, write $Q = [t_0, t_1] \times [0, 1]$, and let $\kappa : \mathbb{R}^2 \to \mathbb{R}$
be almost everywhere strongly measurable on $Q$ with $k_{\min} \le \kappa \le k_{\max}$ almost
everywhere on $Q$ for some constants $0 < k_{\min} \le k_{\max}$. Norms $\|\cdot\|$ are norms in
$L^2(0,1)$.

For a forcing $F$, a [weak solution](is-weak-parabolic-solution.md) of
$\partial_t u = \partial_x(\kappa\, \partial_x u) + F$ with zero boundary values is a pair of
functions $u, u_x : \mathbb{R}^2 \to \mathbb{R}$ such that

- for every $t \in [t_0, t_1]$ the slice $u(t, \cdot)$ is in $L^2(0,1)$, and
  $t \mapsto u(t, \cdot)$ is continuous on $[t_0, t_1]$ for the $L^2(0,1)$ distance;
- for almost every $t \in [t_0, t_1]$, the slice $u(t, \cdot)$ agrees almost everywhere on $[0, 1]$
  with an [$H^1_0(0,1)$ function](../../../Analysis/partial-differential-equations/weak-solutions-of-elliptic-equations/weak-h10.md)
  (a primitive $x \mapsto \int_0^x g$ of some $g \in L^2(0,1)$ with $\int_0^1 g = 0$) whose weak
  derivative $g$ agrees almost everywhere on $[0, 1]$ with $u_x(t, \cdot)$;
- $u$ and $u_x$ are in $L^2(Q)$;
- for every [test function](parabolic-test.md) $\varphi$, that is, every $C^\infty$ function on
  $\mathbb{R}^2$ whose support is contained in $(t_0, t_1) \times (0, 1)$, the product $F \varphi$
  is integrable on $Q$ and

$$\int_{t_0}^{t_1} \int_0^1 \bigl(-u\, \partial_t \varphi + \kappa\, u_x\, \partial_x \varphi\bigr)\, dx\, dt = \int_{t_0}^{t_1} \int_0^1 F \varphi \, dx\, dt.$$

Assume the energy identity for the homogeneous equation: for every weak solution $(w, w_x)$ with
forcing $F = 0$ and every $\tau \in [t_0, t_1]$,

$$\|w(\tau, \cdot)\|^2 + 2 \int_{t_0}^{\tau} \int_0^1 \kappa\, w_x^2 \, dx\, dt = \|w(t_0, \cdot)\|^2.$$

Let $(u, u_x)$ and $(u', u'_x)$ be weak solutions with the same forcing $F$, and let
$u_0 : \mathbb{R} \to \mathbb{R}$ satisfy $\|u(t_0, \cdot) - u_0\| = 0$ and
$\|u'(t_0, \cdot) - u_0\| = 0$. Then for every $t \in [t_0, t_1]$, $u'(t, \cdot) = u(t, \cdot)$
almost everywhere on $[0, 1]$.

The energy identity is an assumption of this statement; it is not proved here. The difference of
the two solutions is a weak solution with forcing $0$ and initial value $0$, and the identity with
$\kappa \ge k_{\min} > 0$ forces its norm to vanish at every time.
