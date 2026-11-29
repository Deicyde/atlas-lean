# Fast die-out, survival probability

Let $G$ be a finite connected simple graph with vertex set $V$ of size $n$, and let $\beta > 0$. The
SIS process on $G$ with infection rate $\beta$ and recovery rate $1$ is the continuous-time
Markov chain on the subsets $X$ of $V$ (the infected vertices) in which each $i \in X$ recovers
(the chain jumps to $X \setminus \{i\}$) at rate $1$, and each $i \notin X$ becomes infected (the
chain jumps to $X \cup \{i\}$) at rate $\beta$ times the number of neighbours of $i$ in $X$.
Write $X(t)$ for the state at time $t \ge 0$ of the process started from $X(0) = X_0$, and
$\tau = \inf\{t \ge 0 : X(t) = \emptyset\}$ for its extinction time ($\tau = \infty$ if the
process never dies out).

Let $\rho(A)$ be the spectral radius of the adjacency matrix $A$ of $G$, the largest absolute
value of its complex eigenvalues. Assume $\beta \rho(A) < 1$. Then for every $X_0 \subseteq V$
and every $t \ge 0$,

$$P(X(t) \ne \emptyset) \le \sqrt{n\, |X_0|}\, \exp\bigl((\beta \rho(A) - 1) t\bigr).$$

## Sources

- A. Ganesh, L. Massoulié and D. Towsley, "The effect of network topology on the spread of epidemics", in *Proceedings of IEEE INFOCOM 2005*, vol. 2, pp. 1455–1466, Theorem 3.1, doi:10.1109/INFCOM.2005.1498374.
