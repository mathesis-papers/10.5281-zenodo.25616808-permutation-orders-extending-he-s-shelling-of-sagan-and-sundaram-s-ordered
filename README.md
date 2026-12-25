# Permutation orders extending He's shelling of Sagan and Sundaram's ordered partitions with block sizes one modulo d

**Authors:** Haobo Ma, Wenlin Zhang

We extend Zixuan He's affirmative answer (4 December 2026, WRS-P003289-v1, Theorem 5.1, p. 6) to Sagan and Sundaram's Question 6.6 (arXiv:2506.23355v3, §6, p. 40) by characterizing the permutation orders in a shelling that keeps all maximal chains through each permutation consecutive. For ordered partitions of [n] with block sizes 1 mod d, where n,d ≥ 1, the criterion tests rearrangements of at most d+1 consecutive letters within a block. Passing to any proper multiple of d preserves these orders. The inclusion is strict exactly when n ≥ d+2. The largest set of permutations that can start such an order in any sequence has size (min{n,d+1})!.

- PDF: [frozen public file](paper.pdf)
- DOI: [https://doi.org/10.5281/zenodo.25616809](https://doi.org/10.5281/zenodo.25616809)
- Concept DOI: [https://doi.org/10.5281/zenodo.25616808](https://doi.org/10.5281/zenodo.25616808)
- License: CC-BY-4.0
- Version: 3
- Mathesis record: [sagan-sundaram-remainder-one-shellability](https://mathesis-omega-research.apps.chrono-ai.fun/papers/sagan-sundaram-remainder-one-shellability?version=3)

## How to cite

Haobo Ma, Wenlin Zhang (2026). Permutation orders extending He's shelling of Sagan and Sundaram's ordered partitions with block sizes one modulo d. Mathesis, version 3. https://doi.org/10.5281/zenodo.25616809

## Statement progress

| Statement | Formalization status | Source | Verification basis |
|---|---|---|---|
| Theorem (s1) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d01bb43500297140478493e6b2d09c923a00c388/D5/S3/Combinatorics/Partitions/SaganSundaramShelling/Question66.lean) | No public receipt |
| Corollary (s2) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d01bb43500297140478493e6b2d09c923a00c388/D5/S3/Combinatorics/Partitions/SaganSundaramShelling/Question66.lean) | No public receipt |
| Corollary (s3) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d01bb43500297140478493e6b2d09c923a00c388/D5/S3/Combinatorics/Partitions/SaganSundaramShelling/Question66.lean) | No public receipt |
| Corollary (s4) | preparing | [Lean source](https://github.com/the-omega-institute/trureturing/blob/d01bb43500297140478493e6b2d09c923a00c388/D5/S3/Combinatorics/Partitions/SaganSundaramShelling/Question66.lean) | No public receipt |

## Prove a result from this paper

For a ready paper-owned target, read its statement, mathematical value and source in `lean/targets.json`, then the exact proposition in `lean/targets/TARGET_ID/Target.lean`. In GitHub's browser editor, edit `lean/proofs/TARGET_ID/Solution.lean` and optional helpers under `lean/proofs/TARGET_ID/Modules/`, then open one target per pull request. Read the **Mathesis paper proof** check on that revision. This route needs no local Rust or Lean build, NyxID API token or shared-request registration. See [CONTRIBUTING.md](CONTRIBUTING.md) for the proof declaration, optional local setup and other contribution routes.

Mathesis aggregates paper targets and existing shared requests in one task pool and leaderboard, preserving original proof evidence and existing credit eligibility. Original paper authors and proof contributors remain separate; `formalization/nodes.json` retains the projected statement evidence and attribution. If this repository has no ready paper-owned target, follow the target's linked action in the Mathesis task pool.
