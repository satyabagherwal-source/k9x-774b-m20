# Candidate Directive: Late Progress Events Reviving Finished Transfers & Clock Inversion (BUG-TDLN-01)

- **Directive ID**: `CD-REV-252460`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `beautifulrem-tdl-next`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/beautifulrem-tdl-next-learnings.md`
- **Observed At**: 2026-12-28T09:16:11.861Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Concurrency control models must treat state machine transitions and telemetry samples as separate classification categories; timestamps alone cannot arbitrate precedence across distinct event semantics.
```

## Identified Root Cause / Problem
`is_stale_transfer_update` relied on a naive boolean flag (`progress_only`) and timestamp ordering without differentiating update origins (`TransferUpdateKind`: `Progress`, `StateChange`, `Snapshot`, `Claim`). Terminal states were not immune to incoming `Progress` events if the progress event possessed a timestamp $\ge$ the terminal transition timestamp.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
