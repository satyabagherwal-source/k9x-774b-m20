# Candidate Directive: Infinite Vector Repair Loop on Missing Gateway Key (BUG-PAGEVEC-01)

- **Directive ID**: `CD-REV-50C825`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `ontos-ai-knowhere`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/ontos-ai-knowhere-learnings.md`
- **Observed At**: 2026-12-22T08:06:28.548Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Background convergence algorithms must evaluate operational capability invariants (`page_vectors_available()`), not merely desired state invariants (`state.page_vectors == "every_page"`). If the infrastructure cannot fulfill the desired state, the state-machine must mark the task settled.
```

## Identified Root Cause / Problem
Tight coupling between page rendering logic and vector indexing. The code checked `VISUAL_RETRIEVAL_ENABLED` for image extraction but lacked a unified capability check (`page_vectors_available()`) verifying that BOTH visual retrieval was enabled AND an embedding gateway was configured (`embeddings_configured()`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
