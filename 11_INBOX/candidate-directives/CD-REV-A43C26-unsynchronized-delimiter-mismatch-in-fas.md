# Candidate Directive: Unsynchronized Delimiter Mismatch in Fast-Path Projections (BUG-XAN-01)

- **Directive ID**: `CD-REV-A43C26`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `medialab-xan`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/medialab-xan-learnings.md`
- **Observed At**: 2026-12-12T10:15:13.731Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Fast-path optimizations that bypass record translation MUST explicitly synchronize reader and writer serialization metadata. Any uncopied transport-level parameter defaults to arbitrary values.
```

## Identified Root Cause / Problem
`Config::new(&args.flag_output)` initialized a clean `wconfig` with standard default settings (`delimiter: b','`). The input configuration `rconfig` had its delimiter mutated via `.delimiter(args.flag_delimiter)`, but this state was never synchronized with `wconfig` prior to constructing `simd_writer()`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
