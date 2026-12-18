# Candidate Directive: MTP Speculative Token Drift After DWM Domain Fine-Tuning (BUG-CF35B-01)

- **Directive ID**: `CD-REV-5A3DFC`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-blackfrost-ai-cyber-frost-35b`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-blackfrost-ai-cyber-frost-35b-learnings.md`
- **Observed At**: 2026-12-18T13:03:02.247Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Auxiliary speculative heads are tightly coupled to the exact baseline activations. When fine-tuning or modifying domain weights of base models, speculative decoding heads must be validated independently and replaced or re-trained via isolated workflows.
```

## Identified Root Cause / Problem
The DWM adapter training pipeline updated intermediate layer norms and projections, but the speculative draft head parameters (`mtp.*`) were either corrupted during LoRA blending or left in an inconsistent state relative to the primary layer output activations.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
