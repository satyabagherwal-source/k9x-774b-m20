# Candidate Directive: Silent Upstream Ownership Drift & Broken Reference Links (BUG-OSIA-01)

- **Directive ID**: `CD-REV-76A2EE`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `dkhamsing-open-source-ios-apps`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/dkhamsing-open-source-ios-apps-learnings.md`
- **Observed At**: 2026-12-13T08:11:40.915Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Persistent entity references MUST be audited periodically against the upstream identity provider. Store the canonical identifier (`repo.full_name`) rather than trusting user-submitted link permanence.
```

## Identified Root Cause / Problem
GitHub handles user account migrations and repository transfers by retaining implicit 301 redirects. When users delete or re-register old namespaces, these redirects break or expose users to potential namespace takeover. No automated assertion enforced canonical name verification against the GitHub API's `full_name` attribute.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
