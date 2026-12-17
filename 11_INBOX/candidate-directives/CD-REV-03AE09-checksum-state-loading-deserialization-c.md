# Candidate Directive: Checksum State Loading Deserialization Crash & Spurious Loader Animation (BUG-CHECKSUM-01)

- **Directive ID**: `CD-REV-03AE09`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `amir1376-ab-download-manager`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/amir1376-ab-download-manager-learnings.md`
- **Observed At**: 2026-12-17T10:09:43.028Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Parsing boundary types from disk must always be guarded with fail-safe fallbacks. View rendering must never couple infinite animation clocks to idle state tokens.
```

## Identified Root Cause / Problem
`FileChecksum.fromString(downloadItem.fileChecksum)` made an uncontained assertion about persisted database integrity. Simultaneously, presentation components bound animation clocks directly to `ChecksumStatus.Waiting` rather than checking `collectAsState.isChecking`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
