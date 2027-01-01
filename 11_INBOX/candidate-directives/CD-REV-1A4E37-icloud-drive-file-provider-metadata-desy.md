# Candidate Directive: iCloud Drive File Provider Metadata Desynchronization & Finder Freezes (BUG-PUREMAC-01)

- **Directive ID**: `CD-REV-1A4E37`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `momenbasel-puremac`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/momenbasel-puremac-learnings.md`
- **Observed At**: 2027-01-01T08:15:30.496Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Modern operating system file synchronization frameworks maintain state machines outside the raw filesystem. Any directory tied to dynamic virtual filesystems (`FileProvider`, `FUSE`) must be treated as kernel-adjacent state, not generic disk cache.
```

## Identified Root Cause / Problem
The scanner treated all paths in `~/Library/Caches` as disposable junk. When it wiped `com.apple.bird` and `com.apple.FileProvider` caches, or unlinked files within synced desktop/document containers via standard `unlink(2)`, `fileproviderd` lost track of live inodes. Finder operations were forced into synchronous cloud reconciliation routines on every read.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
