# Candidate Directive: Orphaned Ghost Conversations from Unauthenticated Plugin Initialization (BUG-ANTUMI-01)

- **Directive ID**: `CD-REV-5A2F9C`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `flyhero-antumi`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/flyhero-antumi-learnings.md`
- **Observed At**: 2026-12-25T10:29:49.961Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Whenever resource allocation spans asynchronous network or IPC boundaries, IDs must be injected from the outer orchestration layer down, allowing `catch`-block compensation routines to target the specific uncommitted resource without leaking identifiers to callers.
```

## Identified Root Cause / Problem
Missing atomic compensation lifecycle in the plugin bridge. The core service created resources optimistically and lacked a cleanup rollback path keyed by ID when `chats.create` rejected downstream.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
