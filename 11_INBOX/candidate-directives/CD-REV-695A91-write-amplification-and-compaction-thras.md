# Candidate Directive: Write Amplification and Compaction Thrashing via MVCC Point Deletes (BUG-TYPEDB-01)

- **Directive ID**: `CD-REV-695A91`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `typedb-typedb`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/typedb-typedb-learnings.md`
- **Observed At**: 2026-12-04T13:57:25.809Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Batch deletion across sorted key-value engines MUST track interval boundaries and emit `delete_range(start, end)` operations. Discrete deletes are an anti-pattern for sequential multi-version compaction.
```

## Identified Root Cause / Problem
Architecture assumed RocksDB would easily absorb scattered point tombstones. Instead, the storage layer flooded the engine with discrete delete records instead of grouping contiguous key versions into single RocksDB range delete markers (`delete_range`). Additionally, the cleanup supervisor failed to check if `range_start >= range_end` before initiating queue splitting.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
