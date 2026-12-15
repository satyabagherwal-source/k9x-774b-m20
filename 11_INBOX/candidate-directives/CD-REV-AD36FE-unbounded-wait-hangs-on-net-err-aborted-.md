# Candidate Directive: Unbounded Wait Hangs on `net::ERR_ABORTED` (BUG-PLAYWRIGHT-02)

- **Directive ID**: `CD-REV-AD36FE`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `scrapy-plugins-scrapy-playwright`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/scrapy-plugins-scrapy-playwright-learnings.md`
- **Observed At**: 2026-12-15T08:05:10.203Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never let an asynchronous synchronization primitive await indefinitely based on an inferred state transition from a loose error string.
```

## Identified Root Cause / Problem
Lack of timeout bounding on an external event signal (`download_ready.wait()`) when reacting to an ambiguous error code (`net::ERR_ABORTED` can mean an intentional cancel, a network glitch, or a binary download).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
