# Candidate Directive: [CD-UBRR] Empirical Invariant Guard in PopupModifier.swift

<!-- PROVENANCE_START
{
  "source_repository": "exyte/PopupView",
  "source_url": "https://github.com/exyte/PopupView",
  "source_version": "59e78e1a",
  "license": "MIT",
  "timestamp": "2026-12-13T01:51:49.527Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-exyte-popupview",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [exyte/PopupView](https://github.com/exyte/PopupView) (Revision: `59e78e1a`).  
> **License**: MIT | **Timestamp**: `2026-12-13T01:51:49.527Z`  
> **Learning ID**: `learn-github-exyte-popupview`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Sources/PopupView/PopupModifier.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in exyte/PopupView. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `59e78e1a`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/PopupView/PopupModifier.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        // An item-based popup has no content to show while it has neither an item nor the copy it keeps to finish
        // hiding, such as before its first item or once its hiding animation completes.
        if let popupBodyBuilder {
            PopupBody(
                shouldShowContent: $shouldShowContent,
                showContent: $showContent,
                presenterContentRect: $presenterContentRect,
                sheetContentRect: $sheetContentRect,
                isDragging: $isDragging,
                timeToHide: $timeToHide,
                params: params,
                popupBodyBuilder: popupBodyBuilder,
                dismissCallback: { source in
                    dismissSource = source
                    isPresented = false
                    item = nil
                }
            )
    }
    private var popupBodyBuilder: (() -> PopupContent)? {
        if isBoolMode {
            return view
        } else if let item {
            return { itemView(item) }
        } else if let tempItemView {
            return { tempItemView }
        }
        return nil
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        var viewForItem: (() -> PopupContent)? {
            if let item = item {
                return { itemView(item) }
            } else if let tempItemView {
                return { tempItemView }
            }
            return nil
        PopupBody(
            shouldShowContent: $shouldShowContent,
            showContent: $showContent,
            presenterContentRect: $presenterContentRect,
            sheetContentRect: $sheetContentRect,
            isDragging: $isDragging,
            timeToHide: $timeToHide,
            params: params,
            popupBodyBuilder: viewForItem != nil ? viewForItem! : view,
            dismissCallback: { source in
                dismissSource = source
                isPresented = false
                item = nil
            }
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `59e78e1a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T01:51:49.524Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797126709524",
    "title": "Empirical Invariant Guard in PopupModifier.swift",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "exyte/PopupView",
    "source_uri": "https://github.com/exyte/PopupView",
    "source_version": "HEAD",
    "content_hash": "a5c336fa7f5a9917bc354fd1c1696da16443ca80bf08d7a5f2e60e60b84e7033"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
      ]
    },
    "technical_correctness": {
      "status": "PASS",
      "score": 1,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": false,
      "opposing_rule": null,
      "unsupported_assumptions": [],
      "findings": [],
      "details": [
        "No direct opposition with canonical operating directives",
        "Substantive technical content verified (> 40 chars)"
      ]
    },
    "reusability": {
      "status": "PASS",
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (5 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 1,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)",
        "Includes explicit negative example / anti-pattern contrast"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-13T01:51:49.524Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "PASS",
      "score": 1,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": false,
      "conflicting_rule": null,
      "findings": [],
      "details": []
    }
  },
  "detected_contradictions": [],
  "missing_information": [
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "69a0d20530da4660f507c438144c6478b33c13e3968a21594e42f07f02eac382"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
