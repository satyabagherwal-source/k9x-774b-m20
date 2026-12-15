# Candidate Directive: Stripe Crypto Onramp Hosted Gateway Session Deadlock (BUG-ONRAMP-02)

- **Directive ID**: `CD-REV-4E9282`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `bitterbot-ai-bitterbot-desktop`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/bitterbot-ai-bitterbot-desktop-learnings.md`
- **Observed At**: 2026-12-15T01:36:15.938Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Distributed desktop agents depending on hosted auxiliary microservices MUST incorporate local credential bypass paths (`pnpm bitterbot doctor-wallet`) and fail-fast timeouts.
```

## Identified Root Cause / Problem
The client pointed to a domain (`onramp.bitterbot.ai`) whose backend microservice (a Hono app on Railway) had not completed DNS configuration or live Stripe key provisioning. Furthermore, the client code had no fallback to local user-provided Stripe keys when the hosted endpoint was unavailable.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
