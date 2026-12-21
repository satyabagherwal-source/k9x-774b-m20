# Candidate Directive: TOCTOU Protocol Factory Nullification in Concurrent `connection_lost` (BUG-AIOHTTP-02)

- **Directive ID**: `CD-REV-B17076`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `aio-libs-aiohttp`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/aio-libs-aiohttp-learnings.md`
- **Observed At**: 2026-12-21T12:02:09.760Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Any mutable callback reference cleared in a transport callback (`connection_lost`) must be verified for non-nullness immediately following any point where the coroutine yielded control to the event loop.
```

## Identified Root Cause / Problem
Asymmetric teardown timing. A state boolean (`_force_close`) was checked only at the loop header rather than immediately after yielding execution to the event loop via `await self._waiter`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
