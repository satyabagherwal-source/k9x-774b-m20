# Candidate Directive: Option Injection via Exec Placeholder Without Extension (BUG-FD-2236)

- **Directive ID**: `CD-REV-6E88D5`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `sharkdp-fd`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/sharkdp-fd-learnings.md`
- **Observed At**: 2026-12-13T09:33:54.676Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Security invariants (such as option-injection shielding) must be enforced at the shared domain model layer or formatting boundary, not isolated in a single presentation helper.
```

## Identified Root Cause / Problem
`DirEntry::stripped_path()` implemented the dash-check guarding against stripping `./`, but the template expansion function `remove_extension()` in the formatting subsystem operated independently on raw path strings, stripping `./` unconditionally.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
