# Candidate Directive: Gradient Explosion in Mamba State Evolution Across Resampled Spectral Dimensions (BUG-REUSE-02)

- **Directive ID**: `CD-REV-E06227`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-nvidia-nvidia-nemotronlabs-re-use`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-nvidia-nvidia-nemotronlabs-re-use-learnings.md`
- **Observed At**: 2026-12-17T00:16:16.770Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Deep SSM architectures (depth $\ge 20$) require pre-normalization at every recurrent boundary to constrain inputs to the discretization step computation ($\Delta$).
```

## Identified Root Cause / Problem
Recurrent continuous-time state updates accumulate variance across deep stacks (30 sequential blocks). Without pre-layer normalization with strict epsilon barriers, variance grows exponentially along the depth dimension.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
