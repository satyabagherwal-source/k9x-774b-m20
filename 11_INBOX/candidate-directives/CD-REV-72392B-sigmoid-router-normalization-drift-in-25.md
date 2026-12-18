# Candidate Directive: Sigmoid Router Normalization Drift in 256-Expert MoE (BUG-SWIFT-02)

- **Directive ID**: `CD-REV-72392B`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-ukisai-swift-qwen4-35b-a3b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-ukisai-swift-qwen4-35b-a3b-learnings.md`
- **Observed At**: 2026-12-18T17:43:29.394Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Any non-softmax MoE router (e.g., Sigmoid, ReLU, Hardtanh) MUST enforce explicit $L_1$ normalization across the selected top-$k$ expert subset prior to weighted summation.
```

## Identified Root Cause / Problem
Sigmoid routing calculates unnormalized independent probabilities $s_i = \sigma(W_g x)_i$. Taking the top-8 without re-normalizing produces dynamic output scaling $\sum_{i=1}^8 s_i \in (0, 8)$, breaking residual stream equilibrium.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
