# Candidate Directive: Hybrid Linear-Attention Convolution State Boundary Underflow (BUG-TAICHU-01)

- **Directive ID**: `CD-REV-C19A07`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-taichuai-zdtaichu5.0-9b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-taichuai-zdtaichu5.0-9b-learnings.md`
- **Observed At**: 2026-12-05T10:48:46.250Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Convolutional state trackers inside recurrent/linear attention layers must explicitly zero-pad initial historical buffers during single-step token decoding.
```

## Identified Root Cause / Problem
The causal convolution wrapper failed to check if incoming token slice sequence length was smaller than kernel size $k$, neglecting zero-padding initialization when `past_key_values` conv state was uninitialized.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
