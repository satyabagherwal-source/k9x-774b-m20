# Candidate Directive: Path Canonicalization DOS in Master Worker Loop (BUG-SALT-01)

- **Directive ID**: `CD-REV-8B83E7`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `saltstack-salt`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/saltstack-salt-learnings.md`
- **Observed At**: 2026-12-09T09:09:40.914Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
High-frequency path sanitization functions must never touch the physical filesystem (`os.path.realpath`) in worker loops. Path safety checks must be purely lexical (`os.path.normpath`, prefix containment) unless symlink traversal security boundaries explicitly mandate disk resolution.
```

## Identified Root Cause / Problem
`localfs_key.list_all` invoked `clean_path()` and `valid_id()` for every single minion key entry in the filesystem. Both functions repeatedly invoked `os.path.realpath`, resolving symlinks against the filesystem per key on every RPC cycle. On clusters with thousands of minions, this introduced an $O(N)$ filesystem hit per command, creating massive GIL contention.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
