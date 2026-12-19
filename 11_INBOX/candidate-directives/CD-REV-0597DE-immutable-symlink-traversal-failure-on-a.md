# Candidate Directive: Immutable Symlink Traversal Failure on Atomic Linux Distros (BUG-LINUX-01)

- **Directive ID**: `CD-REV-0597DE`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `tw93-pake`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/tw93-pake-learnings.md`
- **Observed At**: 2026-12-19T08:11:04.913Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never reject symlinks outright when verifying user directory hierarchies on POSIX systems. Canonicalize both the boundary base directory and the target directory before testing containment.
```

## Identified Root Cause / Problem
On Bazzite and other Fedora Atomic/ostree-based distributions, `/home` is not a physical directory; it is a symlink pointing to `/var/home`. The sandbox security invariant checking path ancestry unconditionally rejected any path whose canonicalized ancestor resolved through a symbolic link to prevent path traversal attacks. Because `/home/$USER` traversed the `/home -> /var/home` symlink, every file operation within the user's home directory threw an `IOException`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
