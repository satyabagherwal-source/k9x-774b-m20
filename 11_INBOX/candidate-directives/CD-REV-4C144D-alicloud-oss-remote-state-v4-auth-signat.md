# Candidate Directive: AliCloud OSS Remote State V4 Auth Signature Failure & Credential Redundancy (BUG-OSS-V4-01)

- **Directive ID**: `CD-REV-4C144D`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `opentofu-opentofu`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/opentofu-opentofu-learnings.md`
- **Observed At**: 2026-12-12T08:49:36.357Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Interface unification. A single concrete type can satisfy both the factory provider interface (`GetCredentials() oss.Credentials`) and the target product interface (`oss.Credentials`) by returning its own pointer receiver (`return c`), collapsing heap allocations and compile-time indirection.
```

## Identified Root Cause / Problem
The OSS SDK v3 requires an implementation of `oss.CredentialsProvider`, which returns an `oss.Credentials` interface. Constructing two distinct types where one merely mirrors the other creates dead code, multiple allocations, and structural fragility.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
