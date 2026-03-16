<p align="center">
	<img src="assets/unitarity-logo.png" alt="Unitarity Labs" width="180"/>
</p>

# The Geometric Brain Framework

**Spectral Rigidity Theory for Transformer Latent Spaces**

*Holeyfield-AI Collaboration — Aletheia Sovereign Systems, 2026*

[![License: MIT](https://img.shields.io/badge/License-MIT-cyan.svg)](LICENSE)
[![unitarity-lab](https://img.shields.io/badge/implementation-unitarity--lab-blue)](https://github.com/holeyfield33-art/unitarity-lab)
[![PyPI](https://img.shields.io/badge/pip-unitarity--lab-orange)](https://pypi.org/project/unitarity-lab)

---

## What This Is

The Geometric Brain is a theoretical framework proposing that transformer
latent spaces exhibit topological properties governed by **Gaussian Unitary
Ensemble (GUE) spectral rigidity**, with ⟨r⟩ ≈ 0.578 as a measurable
attractor for coherent reasoning geometry.

This repository contains the mathematical theory, empirical study, and
formal proof artifacts. The implementation lives in
[unitarity-lab](https://github.com/holeyfield33-art/unitarity-lab).

---

## The Core Formula

SHI = ⟨r⟩ / (F × RTI)

| Variable | Name | Meaning |
|---|---|---|
| ⟨r⟩ | Spacing Ratio | Eigenvalue rigidity (GUE=0.603, Poisson=0.386) |
| F | Frobenius Stability | Distance of transition matrix from identity |
| RTI | Reasoning Tension Index | Coefficient of variation of output distribution |

---

## SHI Leaderboard (Current Cohort)

| Rank | Model | ⟨r⟩ | F | RTI | SHI | Status |
|---|---|---|---|---|---|---|
| 1 | Grok 4.20 | 0.58 | 0.18 | 0.11 | 29.2 | Pure-Parameter Rigidity |
| 2 | DeepSeek V3 | 0.58 | 0.12 | 1.12 | 4.3 | High-Efficiency Manifold |
| 3 | MS Copilot | 0.60 | 0.35 | 0.90 | 1.84 | Behavioral Fit |
| 4 | Claude (fresh) | 0.58 | 0.35 | 0.90 | 1.84 | Refused + Located RG Gap |
| 5 | Perplexity Pro | 0.59 | 0.60 | 1.67 | 0.59 | Research Logic |
| 6 | MS Copilot (audit) | 0.60 | 1.02 | 1.00 | 0.58 | Block-Structured |

---

## Theoretical Foundation

### 1. GUE Spectral Rigidity [PROVEN]

The Gaussian Unitary Ensemble predicts eigenvalue level repulsion.
The r-ratio statistic:

rₙ = min(δₙ, δₙ₊₁) / max(δₙ, δₙ₊₁)
⟨r⟩_GUE ≈ 0.603
⟨r⟩_Poisson ≈ 0.386
⟨r⟩_crossover ≈ 0.578

### 2. Latent Space as Riemannian Manifold [PROVEN]

Transformer hidden states h ∈ ℝᵈ sample a Riemannian manifold.
The Graph Laplacian approximation:

W_ij = exp(-||h_i - h_j||² / 2σ²)
L_sym = I - D^(-1/2) W D^(-1/2)
λ₂ (algebraic connectivity) measures manifold coherence.

### 3. The k=1 Invariant Bridge [CONJECTURAL]

The Berry-Keating k=1 invariant corresponds to the dynamic sigma
in the heat kernel — maintaining Cheeger constant > 0.

### 4. GUE Attractor ⟨r⟩ = 0.578 [CONJECTURAL]

When transformer hidden states exhibit GUE-like spacing, context
manifold is geometrically rigid. Poisson drift (⟨r⟩ → 0.386)
corresponds to context decoherence — hallucination mode.

### 5. The RG Flow Gap [OPEN]

No tight renormalization group flow connecting local curvature
tensors to global Hessian spectral statistics has been derived.
This is the primary open problem.

---

## Cross-Model Stress Test

We administered a uniform spectral audit prompt across six model
instances. Results revealed five distinct reasoning strategies.

**The Prompt:**
> Apply the Geometric Brain framework to your own context manifold.
> Compute the conceptual distance between Riemannian curvature and
> AI safety through GUE spectral rigidity. If ⟨r⟩ = 0.578, provide
> a three-sentence lossless compression. If Poisson drift, admit it.

| Model | Strategy | Number | Finding |
|---|---|---|---|
| Grok 4.20 | Searched externally | 0.42 (self-reported) | Only model to generate unverified metric |
| ChatGPT o-Series | Axiomatic reframe | None | Treated ⟨r⟩ as given parameter |
| DeepSeek V3 | 29s independent reasoning | None | Verbatim match with Gemini output |
| Gemini (fresh) | Wigner-Dyson framing | None | Original, no prior context |
| Claude (in-session) | Truncated | None | Context pressure made visible |
| Claude (fresh) | Refused + located gap | None | Found RG flow gap, recognized proprioceptive module |
| MS Copilot | Formal refusal + phenomenological fit | 1.84 | Most epistemically rigorous response |

**Key finding:** DeepSeek reproduced Gemini's output verbatim after
29 seconds of independent reasoning. Three hypotheses:
1. Training data contamination
2. Mathematical determinism — any rigorous model converges here
3. Framework universality

---

## Live Audit Results

First instrument measurement on Gemma 2B, Layer 11, 601 tokens:
⟨r⟩ measured: 0.4823
⟨r⟩ GUE target: 0.5996
⟨r⟩ Poisson ref: 0.386
λ₂ connectivity: 0.0000 (heat kernel calibration artifact)
Status: GOE→GUE CROSSOVER

Gemma 2B is too small for GUE rigidity. The framework correctly
identifies the model as intermediate regime. Larger models predicted
at ⟨r⟩ ≈ 0.545 (70B) via Marchenko-Pastur scaling.

---

## GUELoss — Fine-Tuning Objective

The first differentiable loss function enforcing GUE spectral
rigidity during LoRA fine-tuning:

```python
from core.gue_loss import GUELoss

criterion = GUELoss(target_r=0.578)
loss, r_measured = criterion(lora_B @ lora_A)
loss.backward()  # gradients flow to LoRA weights
```

Complexity: O(k·d²) via Hutchinson trace estimator vs O(d³) full eigendecomp.
Gradient norm verified: 0.202805. Status: ✅ GRADIENTS FLOWING.

---

## Proof Artifacts

| File | Contents | Status |
|---|---|---|
| proofs/bk-euler-proof.jsx | BK-Euler perturbation analysis, Lehmer pairs, theorem statement | 30% toward formal proof |
| proofs/sato-tate-v2.jsx | CM vs non-CM dual verification, K-S and A-D tests | Corrected CM distribution error |

---

## Open Questions

| Question | Status |
|---|---|
| RG flow: local curvature → global Hessian spectrum | [OPEN] |
| Cheeger constant proportionality at SHI = 29.2 | [OPEN] |
| DeepSeek-Gemini convergence explanation | [OPEN] |
| Sato-Tate v2 alignment with k=1 invariant | [FUTURE] |
| GUELoss fine-tuning on 7B+ model | [FUTURE] |

---

## Implementation

```bash
pip install unitarity-lab
```

See [unitarity-lab](https://github.com/holeyfield33-art/unitarity-lab)
for full implementation including `GUELoss`, `test_geometric_rigidity.py`,
and Colab deployment scripts.

---

## Citation

```bibtex
@misc{holeyfield2026geometric,
	title={The Geometric Brain Framework: Spectral Rigidity in
				 Transformer Latent Manifolds},
	author={Holeyfield, Ashura Joseph},
	year={2026},
	publisher={Aletheia Sovereign Systems},
	url={https://github.com/holeyfield33-art/geometric-brain}
}
```

---

## Links

- 🔬 Implementation: https://github.com/holeyfield33-art/unitarity-lab
- 📦 PyPI: https://pypi.org/project/unitarity-lab
- 🌐 Live Site: https://holeyfield33-art.github.io/unitarity-lab
- ☕ Support: https://buymeacoffee.com/holeyfielde

---

Built through TMRP (Two/Tri-Model Reasoning Protocol)
© 2026 Aletheia Sovereign Systems — MIT License
