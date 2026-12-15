# Candidate Directive: Token Boundary Swallowing in Schema Language Server Parser (BUG-VESPA-LS-01)

- **Directive ID**: `CD-REV-19F72A`
- **Status**: `STAGED_FOR_HUMAN_REVIEW`
- **Target Domain**: Domain G (Architecture Intelligence)
- **Source Repository**: `vespa-engine-vespa`
- **Source File**: `/home/runner/work/k9x-774b-m20/k9x-774b-m20/07_PROJECT_LEARNING/vespa-engine-vespa-learnings.md`
- **Observed At**: 2026-12-15T08:20:44.743Z

## Governance Notice
> ⚠️ **HIGH-IMPACT DOMAIN GATE**: This candidate belongs to Domain G, which governs fundamental architecture, human needs, or core invariants. In compliance with Rule 28 and Anti-Drift Invariants, an AI model cannot autonomously promote this record. Explicit human approval is required.

## Staged Rule Invariant
```
Discrete token termination boundaries must be codified as explicit state machine enumerations, never collapsed into boolean flags. Offset calculations on AST token boundaries must be asserted strictly with `beginOffset <= endOffset`.
```

## Identified Root Cause / Problem
Binary boolean flag `multiline` collapsed distinct token-termination rules into an ambiguous branch. Feature lists and ranking expressions require separate boundary mechanics (feature lists break on *any* `}`, expressions break only on *unbalanced* `}`). Furthermore, in `summaryElementsBy`, the start offset was computed with `+ features.length()` instead of `- features.length()`, causing an inverted AST token range `[begin > end]`, breaking downstream AST traversal.

## Rejection / Staging Rationale
- ℹ️ HIGH_IMPACT_DOMAIN_STAGED: Domain G governs structural architecture or core invariants. Mandatory cryptographic human authorization required; AI self-approval blocked.

## Human Review Checklist
- [ ] Verify mathematical correctness and generalizability across all frameworks.
- [ ] Ensure no secret, proprietary token, or workstation path is embedded.
- [ ] Confirm non-contradiction with existing 01_CORE principles.
- [ ] Sign off with explicit `human_authorized: true` to execute promotion.
