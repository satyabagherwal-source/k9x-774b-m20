# Candidate Directive: Inadvertent Phrase Relaxation in CJK/Thai NLP Normalization (BUG-VESPA-966F-2)

- **Directive ID**: `CD-REV-F8B489`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain A (Human & Need Intelligence)
- **Source Repository**: `vespa-engine-vespa`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/vespa-engine-vespa-learnings.md`
- **Observed At**: 2026-12-12T08:10:14.883Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain A, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Whenever downstream query execution engines perform heuristic relaxations (such as converting phrase queries to boolean conjunctions for non-spaced scripts), explicit user grammar requests must carry an immutable override flag.
```

## Identified Root Cause / Problem
Missing boolean state propagation from grammar syntax to AST domain items (`PhraseItem` and segmented single-word `PhraseSegmentItem`).

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain A governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
