# Candidate Directive: Silent Privilege Escalation Hazard in New Member/Group Dialog (BUG-HARBOR-02)

- **Directive ID**: `CD-REV-B2F6A2`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `goharbor-harbor`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/goharbor-harbor-learnings.md`
- **Observed At**: 2026-12-14T10:23:06.841Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Do not manage role authorization controls with open model defaults; components must decouple state and guard validity at the control boundary.
```

## Identified Root Cause / Problem
Model-view state mismatch. `roleId` had a truthy default in TypeScript memory while the DOM UI radio list was not yet mounted or validated against the server-side role schema.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
