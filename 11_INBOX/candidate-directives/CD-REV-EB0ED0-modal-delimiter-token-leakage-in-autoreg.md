# Candidate Directive: Modal Delimiter Token Leakage in Autoregressive Suppression (BUG-JEV-01)

- **Directive ID**: `CD-REV-EB0ED0`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-akhilaaa3-jev-omni`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-akhilaaa3-jev-omni-learnings.md`
- **Observed At**: 2026-12-23T23:25:43.726Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
All synthetic boundary delimiters (e.g., `<turn|>`, `<image|>`, `<audio|>`) must be injected into the runtime inference engine's `suppress_tokens` array to guarantee they are masked out ($-\infty$ logit) during token probability evaluations.
```

## Identified Root Cause / Problem
Token IDs `258882` (`<image|>`) and `258883` (`<audio|>`) share token ID space with general vocabulary extensions in `Gemma4UnifiedProcessor`. Without explicit suppression in the runtime generation config, greedy decoders or softmax sweeps across unmasked token sets evaluate non-zero probability mass over modal boundary tags.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
