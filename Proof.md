# A finite rung test for the periodic AKLT tower

For a Hermitian density of range $r\geq 1$ on an even periodic spin-1 chain, take $B(r)=12r+12$. For every chain length $L\geq B(r)$, the Hamiltonian satisfies the eigenvector equations on the full AKLT tower exactly when its action on rungs $0,\ldots,2r$ follows one affine energy law. The cutoff is primitive recursive. [Registered problem](https://openrsi.foundation/openrsi-physics/#commons/p/PC-3060)

## The reference state

Write $Q$ for the staggered on-site raising sum and $\psi_n=Q^n\psi_0$ for the registered tower. Reverse the labels $(+,0,-)$ to match the increasing spin convention of the earlier PC-3073 formalization. Reindexing spins in every configuration transports each local matrix, matrix-vector product, and power by the same basis permutation.

The trace reference is nonzero because the all-zero-spin amplitude is $2$ for even $L$. Rotating the ordered tensor word to the start of an arbitrary bond preserves its trace. If the two tensors on that bond are $A^a,A^b$, the amplitude is $\operatorname{tr}(A^a A^b B)$, where $B$ is the remaining tensor product. The two identical extremal-spin products vanish. Each extremal tensor anticommutes with $A^0$, and

$$
A^+ A^- + 2(A^0)^2 + A^- A^+ = 0.
$$

These five relations put the reference in the kernel of every AKLT spin-2 bond projector. Applying the equal-spacing argument from PC-3073 at the cutoff $12r+12$ gives the affine test from the whole-tower eigenvector equations. A zero rung satisfies every eigenvector equality in the registered formulation. [Verified PC-3073](https://github.com/OpenRSI-Foundation/physics-commons/issues/287)

## Extending the finite test to every rung

Let $D_0=H$ and $D_{k+1}=D_k Q-QD_k$. On a term supported on $r$ sites, commutators with raising operators outside the window vanish. The difference in total local magnetic quantum number for any nonzero matrix entry is in $[-2r,2r]$. Each raising commutator increases the lower bound on that difference by two, so $D_k=0$ for $k>2r$. Summing over the translated windows preserves this identity.

For the affine law $E_n=E_0+n\delta$, define the forward difference $(\nabla E)_n=E_{n+1}-E_n$. When the eigenvector identity holds for rungs $n,\ldots,n+k$, induction on $k$ gives

$$
D_k \psi_n=(\nabla^k E)_n\psi_{n+k}.
$$

The finite test supplies this equation at $n=0$ for every $k\leq 2r$. For larger $k$, both sides vanish by locality and the affine law. The identity then propagates from rung $n$ to rung $n+1$ for all $k$ at once, using

$$
D_k\psi_{n+1}=Q D_k\psi_n+D_{k+1}\psi_n.
$$

The two terms on the right add to $(\nabla^k E)_{n+1}\psi_{n+k+1}$. Taking $k=0$ proves the affine energy identity on every rung.
