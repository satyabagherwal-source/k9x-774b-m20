# Candidate Directive: Sandboxed Process Permission Ceiling Intersecting with Floor (BUG-SEC-02)

- **Directive ID**: `CD-REV-D18DCB`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `apache-maka`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/apache-maka-learnings.md`
- **Observed At**: 2026-11-29T08:30:23.221Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
The permission checking engine must maintain two distinct boundaries: the **live containment floor** and the **administrative authorization ceiling**. Never intersect a request with the floor if privilege elevation is supported.
```

## Identified Root Cause / Problem
`tools.rs` initialized the tool execution bounds directly from `access.sandbox_floor()`. The floor had network denied. `workspace-processes` intersected its permission check ceiling against that floor *before* evaluating whether the requested permission could be satisfied via user consent.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
