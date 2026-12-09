# Candidate Directive: SSM State Dimension Mismatch on Batched Linear Layer Step (BUG-CLAIRIC-02)

- **Directive ID**: `CD-REV-BF375F`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-cloudflare-clairic`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-cloudflare-clairic-learnings.md`
- **Observed At**: 2026-12-09T09:09:39.134Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Architectural configs with heterogeneous key-value head counts (`16` vs `48`) require explicit head expansion or specialized recurrent kernels that natively support asymmetric head broadcasting.
```

## Identified Root Cause / Problem
Incorrect kernel dispatch mapping linear-attention layers to symmetrical self-attention operators instead of dedicated SSM multi-value head broadcast kernels.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
