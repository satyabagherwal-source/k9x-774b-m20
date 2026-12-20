# Candidate Directive: Symbol Entry Change Stale Preview Bug (BUG-PREVIEW-SYMBOL-UPDATE-02)

- **Directive ID**: `CD-REV-440B04`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `builderio-builder`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/builderio-builder-learnings.md`
- **Observed At**: 2026-12-20T09:25:52.461Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Distributed visual editing architectures that mutate sub-nodes via postMessage require explicit scalar primary-key diffing (such as `entry` or `id`) rather than object-reference checks on option bags.
```

## Identified Root Cause / Problem
The component relied on a shallow comparison of the symbol block options object. When the editor modified the internal symbol ID (`options.entry`), the container object reference remained identical or was not evaluated against incoming delta props, bypassing the fetch invocation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
