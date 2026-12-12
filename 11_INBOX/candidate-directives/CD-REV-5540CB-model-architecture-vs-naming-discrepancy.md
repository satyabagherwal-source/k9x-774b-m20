# Candidate Directive: Model Architecture vs. Naming Discrepancy Failure in Automated Loaders (BUG-ARCH-02)

- **Directive ID**: `CD-REV-5540CB`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings.md`
- **Observed At**: 2026-12-12T08:10:12.898Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
System components must rely strictly on machine-readable manifests (`config.json`) rather than semantic tokens present in namespace identifiers or URLs.
```

## Identified Root Cause / Problem
The distillation process transferred knowledge from an English MPNet teacher into a multilingual XLM-RoBERTa student. The model metadata name reflects the *semantic parentage*, whereas the serialization weights conform strictly to `XLMRobertaModel`.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
