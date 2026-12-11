# Candidate Directive: Accidental Consent Revocation via Repeated Prompt Enter (BUG-RTK-01)

- **Directive ID**: `CD-REV-71FFF9`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `rtk-ai-rtk`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/rtk-ai-rtk-learnings.md`
- **Observed At**: 2026-12-11T12:33:39.048Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Differentiate state initialization prompts from state upgrade prompts. Upgrade prompts must require explicit confirmation to overwrite state and must treat non-answers as "retain status quo."
```

## Identified Root Cause / Problem
The prompt read function did not parameterize whether the question was the initial default-deny setup (`[y/N]`) or a migration verification (`[y/n]`). It collapsed empty string inputs to `false`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
