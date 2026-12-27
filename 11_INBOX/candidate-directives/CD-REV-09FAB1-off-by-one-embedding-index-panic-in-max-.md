# Candidate Directive: Off-By-One Embedding Index Panic in Max Position Alignment (BUG-XLMR-01)

- **Directive ID**: `CD-REV-09FAB1`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-facebookai-xlm-roberta-base`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-facebookai-xlm-roberta-base-learnings.md`
- **Observed At**: 2026-12-27T11:41:22.708Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Architectural limits in tokenizers do not map 1:1 to embedding dimensions when internal representations utilize reserved sentinel offsets. The embedding dimension must reflect $L_{max} + \text{offset}$.
```

## Identified Root Cause / Problem
RoBERTa requires position indices to begin at `pad_token_id + 1` (which is `1 + 1 = 2`). For a maximum sequence length of 512, the final token is assigned position ID:
  $$Pos_{max} = (512 - 1) + 2 = 513$$
  An embedding table of size 512 only supports indices in the range `[0, 511]`. The architecture requires a table of size at least `514` (valid indices `0` through `513`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
