# Candidate Directive: Top-K Group Bias Overflow Under Extreme Sigmoidal Logit Variance (BUG-LING-01)

- **Directive ID**: `CD-REV-AD53C8`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-inclusionai-lingsante-3.1-air-vl`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-inclusionai-lingsante-3.1-air-vl-learnings.md`
- **Observed At**: 2026-12-17T22:58:57.643Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Router computation in fine-grained MoE (512+ experts) must never run in reduced precision (`bfloat16`/`float16`). Always execute routing and group gating in `float32`.
```

## Identified Root Cause / Problem
Upstream projections running in `bfloat16` introduced non-negligible numerical drift into the router projection layer. Unbounded accumulation with `expert_bias` resulted in saturation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
