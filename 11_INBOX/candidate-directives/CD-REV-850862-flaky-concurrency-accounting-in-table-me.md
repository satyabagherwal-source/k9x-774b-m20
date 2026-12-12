# Candidate Directive: Flaky Concurrency Accounting in Table Metadata Reader Tests (BUG-PINOT-CONCURRENCY-02)

- **Directive ID**: `CD-REV-850862`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `apache-pinot`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/apache-pinot-learnings.md`
- **Observed At**: 2026-12-12T11:33:23.987Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Concurrency accounting decrements must happen *before* the trigger event that releases downstream callers, eliminating loopback client-server accounting races.
```

## Identified Root Cause / Problem
In the test's mock HTTP handler, `writeJson(exchange, response)` was invoked *inside* the try block before entering the `finally` block where `activeRequests.decrementAndGet()` resided. As soon as `writeJson` wrote bytes over the local loopback TCP connection, the client thread unblocked, processed the response, and fired the subsequent request #5 before the mock server thread completed the network flush and reached the `finally` block. This resulted in an overlapping count where `activeRequests` reached 2 instead of 1.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
