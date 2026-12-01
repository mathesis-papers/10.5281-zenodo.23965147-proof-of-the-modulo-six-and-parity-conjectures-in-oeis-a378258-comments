# Proof of the modulo-six and parity conjectures in OEIS A378258, Comments

**Authors:** Haobo Ma, Wenlin Zhang

We prove both conjectures in Paul D. Hanna's OEIS A378258, Comments (3 December 2024): its coefficients avoid residues 1 and 5 modulo 6 beyond degree one, and an odd coefficient occurs exactly at a power-of-two index. The normalized rational solution exists, is unique and has integer coefficients. An integral compositional square root gives parity; reflection modulo 3 gives the sharper even-index residues 3 at powers of two and 0 otherwise. The same construction treats every integer parameter q congruent to 1 modulo 4 replacing 5, and gives companion-series parity and exact dyadic valuations for compositional squares.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.23965149](https://doi.org/10.5281/zenodo.23965149)
- Concept DOI: [https://doi.org/10.5281/zenodo.23965147](https://doi.org/10.5281/zenodo.23965147)
- License: CC-BY-4.0
- Version: 2
- Mathesis record: [oeis-a378258-hanna-mod-six](https://mathesis-omega-research.apps.chrono-ai.fun/papers/oeis-a378258-hanna-mod-six?version=2)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Proof of the modulo-six and parity conjectures in OEIS A378258, Comments. Mathesis, version 2. https://doi.org/10.5281/zenodo.23965149

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/01b573fd9b691a4be3a8b0ecbb41b3311eda19b5/D5/S1/Recurrence/Invariants/HannaA378258ModSix.lean) | No public receipt |
| Lemma (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/01b573fd9b691a4be3a8b0ecbb41b3311eda19b5/D5/S1/Recurrence/Invariants/HannaA378258ModSix.lean) | No public receipt |
| Lemma (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/01b573fd9b691a4be3a8b0ecbb41b3311eda19b5/D5/S1/Recurrence/Invariants/HannaA378258ModSix.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/01b573fd9b691a4be3a8b0ecbb41b3311eda19b5/D5/S1/Recurrence/Invariants/HannaA378258ModSix.lean) | No public receipt |
| Corollary (s5) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/01b573fd9b691a4be3a8b0ecbb41b3311eda19b5/D5/S1/Recurrence/Invariants/HannaA378258ModSix.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
