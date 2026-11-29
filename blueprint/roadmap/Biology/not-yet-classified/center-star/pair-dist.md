# Optimal pairwise alignment value

Let $\alpha$ be an alphabet, extended by a gap symbol $-$, and let
$s : (\alpha \cup \{-\}) \times (\alpha \cup \{-\}) \to \mathbb{R}$ be a column score. For strings
$X, Y$ over $\alpha$, a [pairwise alignment](pair-alignment.md) of $X$ and $Y$ is a pair of rows of
equal length over $\alpha \cup \{-\}$ that [become $X$ and $Y$ when the gaps are
deleted](is-pair-alignment-of.md), and its [value](align-value.md) is the sum of the scores of its
columns. The optimal pairwise value $D(X, Y)$ is the infimum of the values of all pairwise
alignments of $X$ and $Y$, taken in $\mathbb{R}$ with the convention that the infimum of a set that
is not bounded below is $0$.

The [center-star bound](center-star-bound.md) assumes, as hypotheses, that
for all strings $U, V$, the number $D(U, V)$ is at most the value of every pairwise alignment of $U$
and $V$ and equals the value of one of them.
