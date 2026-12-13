# Candidate Directive: Downstream State Dict Key Collision Across MMDetection/TorchHub (BUG-VHOPE-01)

- **Directive ID**: `CD-REV-FFA581`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-psrben-visionhope`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-psrben-visionhope-learnings.md`
- **Observed At**: 2026-12-13T16:09:14.455Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Checkpoint export code MUST normalize state dictionaries to root submodule paths before serializing weights to distribution hubs.
```

## Identified Root Cause / Problem
Checkpoint serializers saved raw state dictionaries from wrapped container modules (`DistributedDataParallel` and MMDetection detector wrappers) without recursive key unwrapping and canonical namespace reconciliation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
