# Candidate Directive: Layer-Dependent Compressed RoPE Theta Drift (BUG-DS41-02)

- **Directive ID**: `CD-REV-E77D7C`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-deepseek-ai-deepseek-v4.1-flash-1017`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings.md`
- **Observed At**: 2026-12-06T11:28:50.543Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Heterogeneous layer architectures with variable compression ratios must couple their positional embedding parameters to per-layer compression factors.
```

## Identified Root Cause / Problem
Hardcoding `self.rope_theta` inside the base attention class instead of indexing the layer-specific `compress_rope_theta` conditional on `compress_ratios[layer_id] > 0`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
