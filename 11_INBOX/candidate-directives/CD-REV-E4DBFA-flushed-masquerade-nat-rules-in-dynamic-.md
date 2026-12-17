# Candidate Directive: Flushed Masquerade NAT Rules in Dynamic Egress Routing (BUG-NETMAKER-01)

- **Directive ID**: `CD-REV-E4DBFA`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `gravitl-netmaker`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/gravitl-netmaker-learnings.md`
- **Observed At**: 2026-12-17T09:21:18.221Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Distributed network daemons modifying OS kernel packet filters must use declarative, atomic transactions instead of destructive sequential shell commands (`flush` followed by `add`).
```

## Identified Root Cause / Problem
Firewall configuration was treated as an ephemeral state rebuilt via a destructive flush-and-recreate pattern without an atomic transaction file (`nft -f`) or state preservation checks for interface NAT chains.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
