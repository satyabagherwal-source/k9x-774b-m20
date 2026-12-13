# Candidate Directive: CLI Flag Visibility Discrepancy Between `-h` and `--help` (BUG-FD-2215)

- **Directive ID**: `CD-REV-5E4DE0`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `sharkdp-fd`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/sharkdp-fd-learnings.md`
- **Observed At**: 2026-12-13T09:33:54.677Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Dual-tier CLI documentation (`-h` vs `--help`) requires explicit terminal footers (e.g. `Use --help for all available flags`) to prevent users from mistaking curated help for missing functionality.
```

## Identified Root Cause / Problem
`fd` actively curates a minimal `-h` screen to prevent cognitive overload by marking non-essential or alternate flags with `hide_short_help = true`. The user confused the `-h` screen with `--help`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
