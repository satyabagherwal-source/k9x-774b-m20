# Candidate Directive: Ingestion Chunk Re-Reading in Multi-Encoding MCAP Bags (BUG-PERF-02)

- **Directive ID**: `CD-REV-2A56C0`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `rerun-io-rerun`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/rerun-io-rerun-learnings.md`
- **Observed At**: 2026-12-19T08:35:22.069Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
In container formats combining multiple compression blocks and varied payload encodings, the decompression boundary must always sit on the outermost loop relative to polymorphic payload deserializers.
```

## Identified Root Cause / Problem
Architectural coupling of encoding dispatch with chunk traversal, rather than decoupling chunk decompression (outer iteration) from inner message channel dispatch (inner iteration).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
