# Annealed probability of a large infected set

Let $p : \mathbb{N} \to \mathbb{R}$, $\lambda \in \mathbb{R}$, $n \in \mathbb{N}$, $t \ge 0$ and
$q \in \mathbb{R}$. For a simple graph $G$ on the vertex set $\{0, \dots, n-1\}$ with degrees
$d_0, \dots, d_{n-1}$ and $2m = \sum_i d_i$, put

$$w(G) = \frac{\prod_i p_{d_i}\, d_i!}{(2m - 1)!!},$$

the Newman–Strogatz–Watts weight of $G$, and $\pi(G) = w(G) / \sum_H w(H)$, the sum running over
all simple graphs $H$ on $\{0, \dots, n-1\}$; when this total weight is $0$, division by zero is
taken to give $0$, so $\pi(G) = 0$ for every $G$.

The contact process on $G$ with infection rate $\lambda$ and recovery rate $1$ is the
continuous-time Markov chain on the subsets $S$ of the vertex set that jumps from $S$ to
$S \setminus \{i\}$ at rate $1$ for each $i \in S$, and to $S \cup \{i\}$ at rate $\lambda$ times
the number of neighbours of $i$ in $S$ for each $i \notin S$. Assume these rates are nonnegative
for every $n$ and every $G$, which amounts to $\lambda \ge 0$. Write $\xi_t$ for the set of
infected vertices at time $t$ of the contact process on $G$ started from all $n$ vertices infected,
and $P_G$ for its law. The annealed probability is

$$\sum_G \pi(G)\, P_G\bigl(|\xi_t| \ge q n\bigr),$$

the probability, over the random graph and the contact process together, that at time $t$ at
least $q n$ vertices are infected. When the total weight $\sum_H w(H)$ is $0$ (for instance when no
simple graph on $n$ vertices has all its degrees in the support of $p$), the annealed probability
is $0$ for every $t$ and $q$.
