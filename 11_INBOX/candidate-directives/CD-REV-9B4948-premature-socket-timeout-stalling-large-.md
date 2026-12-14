# Candidate Directive: Premature Socket Timeout Stalling Large PDF Uploads (BUG-NET-02)

- **Directive ID**: `CD-REV-9B4948`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `vectifyai-pageindex`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/vectifyai-pageindex-learnings.md`
- **Observed At**: 2026-12-14T10:48:16.969Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Streaming file uploads require asymmetric timeouts: body transfer must not be constrained by a single monolithic connect timeout, and underlying socket pools must be audited for timeout retention bugs across connection lifecycles.
```

## Identified Root Cause / Problem
`urllib3` versions prior to 1.26.15 suffered from a defect where a connection returned to the connection pool retained the read/write timeout of the *previous* short request (e.g., a 30-second ping or status check). When `requests` initiated a large file upload over that pooled socket, the old 30-second timeout abruptly aborted the body streaming write.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
