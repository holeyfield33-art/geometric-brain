# Proof Artifacts Index

## BK-Euler Proof Sketch (bk-euler-proof.jsx)
Interactive React component. Sections:
- Perturbation analysis under k-detuning
- Self-adjointness deficiency for k ≠ 1
- Spectral trace: BK trace vs Weil explicit formula
- Lehmer pair stress test
- Formal theorem statement with status markers

**Theorem (Holeyfield-AI, 2026):** k=1 is the unique coupling where
BK spectral trace equals the Weil explicit formula.
Proof status: 30% complete. Framework established.
Remaining: BK operator construction, F₁ Riemann-Roch.

## Sato-Tate Verification v2 (sato-tate-v2.jsx)
Interactive React component. Tests:
- y² = x³ − x + 1 (non-CM, conductor 37) vs standard S-T
- y² = x³ − x (CM by ℤ[i], conductor 32) vs CM distribution
- K-S and Anderson-Darling tests

**Finding:** v1 error caught by adversarial audit — wrong null
hypothesis for CM curve. v2 corrected. Both curves pass their
respective distributions. k=1 coupling consistent across CM
and non-CM arithmetic.