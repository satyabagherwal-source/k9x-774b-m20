# Candidate Directive: Trait Contract Desynchronization in Server/Client Verifiers (BUG-RUSTLS-01)

- **Directive ID**: `CD-REV-CCA56A`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `rustls-rustls`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/rustls-rustls-learnings.md`
- **Observed At**: 2026-12-11T08:41:56.540Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Interface contracts must clearly document all call-sites that depend on advertised capabilities. When capabilities are sent across a network protocol boundary, the requirement to support them across all internal verification paths must be made explicit.
```

## Identified Root Cause / Problem
Inaccurate contract definition in the docstrings and semantic specifications of the traits. The comment originally read:
  `/// Return the list of SignatureSchemes that this verifier will handle, in verify_tls12_signature and verify_tls13_signature calls.`
  This misled implementers into neglecting the certificate identity verification phase (`verify_identity()`), triggering catastrophic failures during TLS certificate validation.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
