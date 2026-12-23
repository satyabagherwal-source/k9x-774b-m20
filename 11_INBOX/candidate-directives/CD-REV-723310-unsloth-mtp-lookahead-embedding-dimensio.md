# Candidate Directive: Unsloth MTP Lookahead Embedding Dimension Desynchronization (BUG-MTP-01)

- **Directive ID**: `CD-REV-723310`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-xtools-at-deepseek-v4-pro-qwen3.5-4b-uncensored-heretic-learnings.md`
- **Observed At**: 2026-12-23T12:01:59.670Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Auxiliary prediction heads (MTP/speculative drafting) that share vocabulary weights must explicitly declare deserialization invariants through fixed adapter tags (`unsloth_fixed_mtp: true`).
```

## Identified Root Cause / Problem
Upstream training scripts dynamically initialized a separate projection tensor for MTP heads. Runtimes assuming standard tied weights threw an `AttributeError` or `RuntimeError` due to missing `shared_head.weight` references during state dict deserialization.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
