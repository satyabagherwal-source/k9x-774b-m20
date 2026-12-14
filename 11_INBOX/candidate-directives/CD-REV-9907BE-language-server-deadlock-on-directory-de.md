# Candidate Directive: Language Server Deadlock on Directory Deletion

- **Directive ID**: `CD-REV-9907BE`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `astral-sh-ruff`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/astral-sh-ruff-learnings.md`
- **Observed At**: 2026-12-14T10:22:29.809Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never invoke synchronization, transactional, or query-engine mutations while holding locks or iterators on concurrent data structures. Collect the keys, drop all locks, and then dispatch mutations.
```

## Identified Root Cause / Problem
`Files::sync_all_recursive` acquired a write lock on a `DashMap` shard within `FilesInner.system_by_path`. While holding that shard write lock, it called a Salsa setter (`file.touch(db)` or revision setter). Calling any Salsa setter acquires an internal Salsa synchronization lock and pauses the writer until all active query execution worker threads drop their database snapshots. Concurrently, a background diagnostic worker thread was resolving a file `b.py` located on that exact same `DashMap` shard. The worker thread could not complete its lookup to release its snapshot because it was blocked waiting for the shard write lock held by `sync_all_recursive`. The setter waited for the worker, and the worker waited for the shard lock—a circular deadlock.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
