# Slow die-out

Let $G$ be a finite connected simple graph with vertex set $V$ of size $n$, and let $\beta > 0$. The
SIS process on $G$ with infection rate $\beta$ and recovery rate $1$ is the continuous-time
Markov chain on the subsets $X$ of $V$ (the infected vertices) in which each $i \in X$ recovers
(the chain jumps to $X \setminus \{i\}$) at rate $1$, and each $i \notin X$ becomes infected (the
chain jumps to $X \cup \{i\}$) at rate $\beta$ times the number of neighbours of $i$ in $X$.
Write $X(t)$ for the state at time $t \ge 0$ of the process started from $X(0) = X_0$, and
$\tau = \inf\{t \ge 0 : X(t) = \emptyset\}$ for its extinction time ($\tau = \infty$ if the
process never dies out).

For a set $S \subseteq V$ let $E(S, S^c)$ be the number of edges of $G$ with one end in $S$ and the
other outside $S$, and for $m \ge 1$ let

$$\eta(G, m) = \min \Bigl\{ \frac{E(S, S^c)}{|S|} : S \subseteq V,\ 1 \le |S| \le m \Bigr\}$$

be the generalized isoperimetric constant. Let

$$K = \sup_{x \ge 1} x^2 \Bigl(\frac{e^{1/2}}{2}\Bigr)^{x - 1},$$

the supremum over real $x \ge 1$.

Let $m$ be an integer with $2 \le m \le \lfloor n/2 \rfloor$, assume $\beta \eta(G, m) > 1$, and
put $r = 1 / (\beta \eta(G, m))$. Then for every nonempty $X_0 \subseteq V$,

$$P\Bigl(\tau > \frac{\lfloor (\beta \eta(G, m))^{m-1} \rfloor}{2m}\Bigr) \ge \frac{1 - r}{e}\,\bigl(1 - K r^m\bigr).$$

## Sources

- A. Ganesh, L. Massoulié and D. Towsley, "The effect of network topology on the spread of epidemics", in *Proceedings of IEEE INFOCOM 2005*, vol. 2, pp. 1455–1466, Theorem 4.1, doi:10.1109/INFCOM.2005.1498374.
