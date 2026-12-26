# Candidate Directive: Retrieval Degradation from Asymmetric Instruction Omission (BUG-BGE-02)

- **Directive ID**: `CD-REV-462F8A`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-baai-bge-small-en-v1.5`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-baai-bge-small-en-v1.5-learnings.md`
- **Observed At**: 2026-12-26T09:51:22.615Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Contrastive dual-encoders frequently encode queries and documents in asymmetric representation spaces; prefixing contracts must be encoded directly into repository SDK wrappers.
```

## Identified Root Cause / Problem
BGE v1.5 models were trained under asymmetric dual-encoder contrastive learning. Queries require the exact prefix:
  `"Represent this sentence for searching relevant passages: "`
  while corpus passages MUST NOT have this prefix. The engineering team indexed both queries and corpus passages raw, causing asymmetric embedding subspace misalignment.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
