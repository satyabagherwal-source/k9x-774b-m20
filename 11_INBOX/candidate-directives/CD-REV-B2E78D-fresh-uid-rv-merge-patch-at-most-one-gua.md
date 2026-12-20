# Candidate Directive: Fresh UID + RV merge patch; at most one guarded retry per the 409 rule above (re-reading the live prior marker with the fixed execute clock to ensure a distinct written value). Digest binds the target and canonical SHA-256 of the non-empty live `spec` (not prior `reconcile.fluxcd.io/requestedAt` or `status`). Terminating targets, suspended targets (`spec.suspend=true` or unreadable), OCI `HelmRepository` (`spec.type=oci` or unreadable), and missing/empty `spec` fail Prepare with `422 action_not_applicable`. Upstream `sourceRef` suspend state is not inspected.: Never a no-op Verified exact stored annotation - 200 applied request stored

- **Directive ID**: `CD-REV-B2E78D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `skyhook-io-radar`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/skyhook-io-radar-learnings.md`
- **Observed At**: Flux `reconcile` (`source.toolkit.fluxcd.io/{GitRepository,OCIRepository,HelmRepository,HelmChart,Bucket}`, `kustomize.toolkit.fluxcd.io/Kustomization`, `helm.toolkit.fluxcd.io/HelmRelease`)

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Never a no-op. Verified exact stored annotation -> `200 applied` (request stored, not controller pickup or reconciliation completion).
```

## Identified Root Cause / Problem
No attempt marker. `observe: false`. Confirmation requires exact target UID and exact written `reconcile.fluxcd.io/requestedAt` value; a stripped, missing, or newer/different value returns `503 dispatch_unknown` without echoing stored annotation values.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
