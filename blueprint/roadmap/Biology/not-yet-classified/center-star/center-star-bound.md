# Center-star approximation

Let $\Sigma$ be an alphabet and write $-$ for the gap symbol. Let
$s : (\Sigma \cup \{-\})^2 \to \mathbb{R}$ be a scoring function with $s(x, x) = 0$ for every
$x \in \Sigma \cup \{-\}$ (in particular $s(-, -) = 0$), $s(x, z) \le s(x, y) + s(y, z)$ and
$s(x, y) = s(y, x)$ for all $x, y, z$.

A pairwise alignment of strings $U, V$ over $\Sigma$ is a pair of rows of equal length over
$\Sigma \cup \{-\}$ that become $U$ and $V$ when the gaps are deleted; its value is the sum of
$s$ over its columns. Assume that for all strings $U, V$ over $\Sigma$ the values of pairwise
alignments of $U$ and $V$ have a least element, and let $D(U, V)$ be this minimum.

Let $k \ge 2$ and let $X_1, \dots, X_k$ be strings over $\Sigma$. A multiple alignment of
$X_1, \dots, X_k$ is a finite sequence of columns in $(\Sigma \cup \{-\})^k$ whose $j$-th row
becomes $X_j$ when the gaps are deleted. For a multiple alignment $A$ and rows $i, j$, let
$V_{ij}(A)$ be the value of the pair of rows $i$ and $j$ of $A$, and let
$V(A) = \sum_{i < j} V_{ij}(A)$ be its sum-of-pairs value.

Assume:

- $c \in \{1, \dots, k\}$ is a center index: $\sum_j D(X_c, X_j) \le \sum_j D(X_i, X_j)$ for every
  $i$;
- $A_c$ is a multiple alignment of $X_1, \dots, X_k$ with $V_{ci}(A_c) = D(X_c, X_i)$ for every
  $i$, so its projection onto rows $c$ and $i$ is an optimal pairwise alignment;
- $A^*$ is a multiple alignment of $X_1, \dots, X_k$ with $V(A^*) \le V(A')$ for every multiple
  alignment $A'$ of $X_1, \dots, X_k$.

Then

$$k\, V(A_c) \le 2 (k - 1)\, V(A^*).$$

## Sources

- Gusfield (1993), Theorem 3.1 (via Lemma 3.1).
