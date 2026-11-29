# Recovery of a positive complex Choi matrix

Let $n$ and $m$ be finite index sets. The Choi matrix of a linear map
$\Phi : M_n(\mathbb{C}) \to M_m(\mathbb{C})$ is the matrix indexed by $n \times m$ with entries
$J(\Phi)_{(i,a),(j,b)} = \Phi(E_{ij})_{ab}$, where $E_{ij}$ is the matrix unit. Let $J$ be a
positive semidefinite complex matrix indexed by $n \times m$. Then $J = \sum_{r=1}^{k} v_r v_r^*$
for some vectors $v_r \in \mathbb{C}^{n \times m}$; for the decomposition chosen in the
construction, let $\Phi_J$ be the [completely positive map](of-choi-matrix.md)
$X \mapsto \sum_r K_r X K_r^*$ with $m \times n$ Kraus matrices $(K_r)_{ai} = (v_r)_{(i,a)}$.
Then the Choi matrix of $\Phi_J$ is $J$, that is, $J(\Phi_J) = J$.
