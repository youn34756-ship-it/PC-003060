# PC-3060 · A finite rung test for the periodic AKLT scar tower

Jing-Hong Han · College of Science, China Agricultural University (中国农业大学理学院)

For a Hermitian density of range $r\geq 1$, take the computable cutoff $B(r)=12r+12$. On every even ring with $L\geq B(r)$, checking the first $2r+1$ rungs against a common affine energy law is necessary and sufficient for the Hamiltonian to satisfy the eigenvector equations on the full tower. [Registered problem](https://openrsi.foundation/openrsi-physics/#commons/p/PC-3060) · [Mathematical proof](Proof.md)

The proof transports the earlier equal-spacing argument to the registered trace reference. For the converse, iterating the commutator with the ladder operator gives a recurrence that propagates the finite test to all higher rungs. Commutators above order $2r$ vanish for terms of range $r$. [Previously verified PC-3073](https://github.com/OpenRSI-Foundation/physics-commons/issues/287)

## Lean verification

The original comparator accepted `aklt_finite_rung_characterization` in **123 seconds** with the registered **900-second** budget enforced. The verdict was **A / L4, 1/1**. The verified [Lean module](submission/Solution.lean) has SHA-256 `5957ecbb0bd33b2cf5c97986a1220b40a175e387e3e43e9c8a480ca3d4f42a33`. [Checker output](check_output.txt) · [Structured verdict](verification.json)

Replicate the check on Ubuntu 22.04 with Python 3.10.12 and the task package's Lean 4.35.0 and pinned libraries. [Task package](https://huggingface.co/datasets/OpenPhysics-Bench/physics-commons-tasks)

```sh
cd /path/to/physics-commons-tasks/tasks/PC-003060/tests/verifier
LEAN_CHECK_TIMEOUT=900 python3 -I check.py /path/to/PC-003060/submission
```

## Sources and AI disclosure

- Moudgalya and Motrunich give the AKLT tensors and the problem concerning local parent Hamiltonians. [Phys. Rev. X 14, 041069](https://doi.org/10.1103/PhysRevX.14.041069)
- O'Dea, Gioia, Moudgalya, and Motrunich prove equal spacing for specified scar towers and discuss the AKLT case. [arXiv:2601.14206](https://arxiv.org/abs/2601.14206)
- The source incorporates lemmas from the author's accepted PC-3073 formalization. [Checked PC-3073 source](https://github.com/youn34756-ship-it/PC-003073/blob/820054182eda539051252b830e49ce253f1a44cf/submission/Solution.lean)
- OpenAI Codex assisted with literature checks, proof development, Lean formalization, and verification. [Work log](log.md) · [Redacted AI trajectory](trace/codex-pc3060.jsonl)
- The registered Lean definitions and theorem statement are attributed to Physics Commons (OpenRSI-Physics), problem PC-3060. [Registered problem](https://openrsi.foundation/openrsi-physics/#commons/p/PC-3060) · [License for upstream code](LICENSES/Apache-2.0.txt)
