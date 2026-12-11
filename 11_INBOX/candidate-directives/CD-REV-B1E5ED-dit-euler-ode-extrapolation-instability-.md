# Candidate Directive: DiT Euler ODE Extrapolation Instability at Step Boundaries (BUG-EMA-01)

- **Directive ID**: `CD-REV-B1E5ED`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-canberkkkkkk-ema-lightning`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-canberkkkkkk-ema-lightning-learnings.md`
- **Observed At**: 2026-12-11T08:59:34.420Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Few-step flow-matching (e.g., 4 steps) operates near the stability boundary of first-order ODE solvers. Dynamic numerical bounding or step clamping before vocoder projection is mandatory to prevent unbounded audio bursts.
```

## Identified Root Cause / Problem
The Euler update vector field $v_\theta$ predicted near $t=1.0$ possesses steep gradients when text alignment conditioning is noisy or unnormalized. Without clamping or midpoint evaluation, numerical drift produces out-of-distribution values for the vocoder.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
