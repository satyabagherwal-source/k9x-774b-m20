# Candidate Directive: Flag Poisoning in Agent Rewrite Hook Delegates (BUG-RTK-02)

- **Directive ID**: `CD-REV-7A8DEF`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `rtk-ai-rtk`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/rtk-ai-rtk-learnings.md`
- **Observed At**: 2026-12-11T12:33:39.048Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Every command wrapper that accepts unconstrained user input strings into a CLI tool must terminate CLI option parsing with `--` prior to the payload variable.
```

## Identified Root Cause / Problem
Failure to separate CLI flags from positional command arguments via the POSIX `--` delimiter in all 6 integration delegates.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
