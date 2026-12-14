# Candidate Directive: DeltaNet Linear Attention State Divergence Under Multi-Turn Agent Conversations (BUG-FROGNANO-01)

- **Directive ID**: `CD-REV-9C8024`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-microsoft-frognano-4b-2609`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-microsoft-frognano-4b-2609-learnings.md`
- **Observed At**: 2026-12-14T09:04:52.193Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Recurrent states in linear attention and SSMs act as unbounded integrators over long sequences; they must be held in 32-bit floats regardless of surrounding model quantization.
```

## Identified Root Cause / Problem
The linear state matrix accumulation $S_t = S_{t-1} A_t + K_t^T V_t$ was evaluated using standard `bfloat16` accumulation in early development builds. With $A_t$ values close to 1.0, precision loss in `bfloat16` prevented proper numerical decay, leading to runaway activation explosion ($\|S_t\|_F > 10^8$).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
