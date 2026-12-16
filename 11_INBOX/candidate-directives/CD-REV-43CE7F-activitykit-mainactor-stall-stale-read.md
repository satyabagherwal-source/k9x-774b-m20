# Candidate Directive: ActivityKit MainActor Stall & Stale Read

- **Directive ID**: `CD-REV-43CE7F`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `uzairansaruzi-hermex`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/uzairansaruzi-hermex-learnings.md`
- **Observed At**: 2026-12-16T08:17:15.754Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Hardware and OS daemon enumerations must always be shifted off-actor via concurrent workers. When wrapping Apple system frameworks, provide dependency-injected `@Sendable` closures to facilitate high-stress asynchronous testing without spinning up system daemons.
```

## Identified Root Cause / Problem
`ActivityKit` communicates with the system-wide daemon via blocking IPC. Calling `Activity.activities` synchronously on the `@MainActor` halted run loop execution until the system daemon responded.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
