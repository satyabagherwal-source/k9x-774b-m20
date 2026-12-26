# Candidate Directive: YaRN RoPE Scaling Out-Of-Bounds Context Desynchronization (BUG-R1-01)

- **Directive ID**: `CD-REV-53E361`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-deepseek-ai-deepseek-r1`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-deepseek-ai-deepseek-r1-learnings.md`
- **Observed At**: 2026-12-26T11:10:36.200Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Long-context extrapolation requires dimensional wavelength partitioning: high frequencies retain local positional resolution, low frequencies interpolate global sequence order, and boundary transitions must be smoothly ramped via hermite/linear blending.
```

## Identified Root Cause / Problem
Failure to apply temperature correction and correct boundary clamping on inverse frequencies $\theta_i = b^{-2i/d}$ for $i \in [0, d/2)$. Dimensions where wavelength $\lambda < 2\pi \cdot \text{beta\_slow}$ must not be interpolated, while dimensions where $\lambda > 2\pi \cdot \text{beta\_fast}$ must be completely interpolated.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
