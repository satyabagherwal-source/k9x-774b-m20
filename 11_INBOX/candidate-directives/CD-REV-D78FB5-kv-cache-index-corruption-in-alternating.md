# Candidate Directive: KV-Cache Index Corruption in Alternating Sliding Window Layers (BUG-MEDG2-02)

- **Directive ID**: `CD-REV-D78FB5`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-google-medgemma-2-e4b-it`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-google-medgemma-2-e4b-it-learnings.md`
- **Observed At**: 2026-12-09T09:34:41.911Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Heterogeneous layer architectures require immutable positional indices; caching containers must isolate layer-specific eviction invariants from global positional state.
```

## Identified Root Cause / Problem
A shared sequence length index variable `cache_position` was mutated in-place by the sliding-window layer logic, polluting subsequent global attention layers in the same decoder block.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
