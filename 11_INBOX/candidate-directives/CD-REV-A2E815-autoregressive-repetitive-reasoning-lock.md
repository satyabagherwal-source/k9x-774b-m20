# Candidate Directive: Autoregressive Repetitive Reasoning Lockup Under FP8 Activation Jitter (BUG-NEX-01)

- **Directive ID**: `CD-REV-A2E815`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-nex-agi-nex-n2.6`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-nex-agi-nex-n2.6-learnings.md`
- **Observed At**: 2026-12-31T17:00:46.338Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Recurrent or hyper-connected state branches must never undergo lossy fixed/dynamic 8-bit quantization; precision degradation in feedback scales causes undamped limit cycles.
```

## Identified Root Cause / Problem
Quantization of hyper-connection scaling parameters (`hc_attn_scale`, `hc_ffn_scale`) along with SSM step sizes (`dt_bias`) collapsed the eigenvalues of the state transition matrix to near 1.0, creating an undamped recurrent state loop that continually rewarded re-generating identical token patterns.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
