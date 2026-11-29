# Kelly's Tree Reconstruction Theorem (1957) in Lean 4

A complete, `sorry`-free Lean 4 (`v4.35.0-rc2` / Mathlib `v4.35.0-rc2`) formalization of **Paul J. Kelly's (1957) tree reconstruction theorem**:

> Every finite tree on at least three vertices is determined up to isomorphism by its deck of vertex-deleted subgraphs.

Matches `ReconstructionConjecture.Hypomorphic` and `ReconstructionConjecture.reconstruction_conjecture.variants.tree` from [`google-deepmind/formal-conjectures`](https://github.com/google-deepmind/formal-conjectures/blob/f606af160664c5a10952e9a957b100a1cd45bbeb/FormalConjectures/Wikipedia/ReconstructionConjecture.lean) verbatim.

## Proof Overview

`KellyTree/Proof.lean` establishes tree reconstructibility via a self-contained centroid and leaf-deleted card analysis:

1. **Deck invariants & paths:** Reconstructs edge count, degree sequence, and treeness from the deck, and directly resolves all path graphs.
2. **Strict unicentroidal case ($2M < n - 1$):** Every leaf-deleted card preserves the unique strict centroid; downward induction on branch size recovers all rooted branch multiplicities.
3. **Bicentroidal case ($2M = n$):** Recovers both half-trees across the unique central edge across all degree pairs via residual cards, leaf-count parity, and stem-length monotonicity.
4. **Half-branch unicentroidal cases ($2M = n - 1$):** Separates asymmetric ($\deg c \ge 3$) and symmetric ($\deg c = 2$) half-branch structures using bicentroidal vs. non-bicentroidal leaf cards and stem-length recovery.

## Verification

```bash
lake build
lake env leanchecker Solution
python3 scripts/check-lean-sources.py
ruby scripts/validate-formalization.rb formalization.yaml
```

Only the three standard Lean axioms (`propext`, `Classical.choice`, `Quot.sound`) are used.

## References

- Paul J. Kelly, *A congruence theorem for trees*, Pacific J. Math. 7 (1957), 961–968, doi:10.2140/pjm.1957.7.961.
