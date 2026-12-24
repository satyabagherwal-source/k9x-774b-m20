# Candidate Directive: Chat Template Delimiter Space Prepend Tokenization Drift (BUG-LLAMA2-01)

- **Directive ID**: `CD-REV-6CC602`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain M (Feedback & Evolution Intelligence)
- **Source Repository**: `hf-meta-llama-llama-2-7b-chat-hf`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-meta-llama-llama-2-7b-chat-hf-learnings.md`
- **Observed At**: 2026-12-24T10:39:26.644Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain M, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Sub-word tokenizers that treat whitespace as first-class token constituents (such as SentencePiece) must have their prompt templates locked at the exact character level, forbidding uncontrolled whitespace string interpolation.
```

## Identified Root Cause / Problem
Failure to account for SentencePiece's `add_prefix_space` semantic behavior in the Hugging Face tokenizer configuration.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain M governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
