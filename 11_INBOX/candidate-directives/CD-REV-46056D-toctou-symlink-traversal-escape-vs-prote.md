# Candidate Directive: TOCTOU & Symlink Traversal Escape vs Protected Symlinks `EACCES` (BUG-MIRRORD-02)

- **Directive ID**: `CD-REV-46056D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `metalbear-co-mirrord`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/metalbear-co-mirrord-learnings.md`
- **Observed At**: 2026-12-09T08:38:29.264Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Strict kernel sandboxing flags (`RESOLVE_IN_ROOT`) can collide with POSIX sticky directory protections (`fs.protected_symlinks`). Resilient systems must detect this edge condition and provide a safe userspace fallback that manually validates paths without triggering kernel follow checks.
```

## Identified Root Cause / Problem
Linux kernel security semantics: in sticky, world-writable directories (like Kubernetes projected volume mounts owned by root), the kernel forbids traversing symlinks that are owned by a different user than the follower. When `mirrord-agent` runs as root, attempting to traverse a symlink owned by the target pod's user triggers an `EACCES` check inside kernel VFS.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
