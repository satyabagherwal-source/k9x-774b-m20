# Candidate Directive: Unconditional Reasoning Cog Render & Missing OSC 9;4 Terminal Progress State

- **Directive ID**: `CD-REV-E19218`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `kuberwastaken-claurst`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/kuberwastaken-claurst-learnings.md`
- **Observed At**: 2026-12-11T10:03:03.676Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
UI state visualization must couple directly to explicit state-machine variants rather than component presence, and terminal escape codes must be strictly capability-gated.
```

## Identified Root Cause / Problem
The UI rendering loop checked for the existence of the turn struct rather than inspecting the inner state machine enum (`TurnState::Thinking` vs `TurnState::Idle` vs `TurnState::ExecutingTool`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
