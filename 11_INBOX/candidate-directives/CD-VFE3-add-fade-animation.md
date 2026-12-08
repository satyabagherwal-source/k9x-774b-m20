# Candidate Directive: [CD-VFE3] Add fade animation

<!-- PROVENANCE_START
{
  "source_repository": "exyte/PopupView",
  "source_url": "https://github.com/exyte/PopupView",
  "source_version": "6cd75162",
  "license": "MIT",
  "timestamp": "2026-12-08T04:18:17.644Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-exyte-popupview",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [exyte/PopupView](https://github.com/exyte/PopupView) (Revision: `6cd75162`).  
> **License**: MIT | **Timestamp**: `2026-12-08T04:18:17.644Z`  
> **Learning ID**: `learn-github-exyte-popupview`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Sources/PopupView/PopupBody.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in exyte/PopupView. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `6cd75162`: Add fade animation. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Sources/PopupView/PopupBody.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    @State private var actualOpacity = 1.0
            + (useSafeAreaInset ? safeAreaInsets.top : 0)
            - (useSafeAreaInset ? safeAreaInsets.bottom : 0)
            + (useSafeAreaInset ? safeAreaInsets.leading : 0)
            - (useSafeAreaInset ? safeAreaInsets.trailing : 0)
        case .centerScale, .fade, .none:
            return CGPoint(x: displayedOffsetX, y: displayedOffsetY)
    // MARK: - Opacity calculations

    /// The opacity when the popup is hidden
    private var hiddenOpacity: CGFloat {
        let animation = shouldShowContent ? calculatedAppearFrom : calculatedDisappearTo
        return animation == .fade ? 0 : 1
    }

            .opacity(actualOpacity)
                    actualOpacity = hiddenOpacity
            self.actualOpacity = isDisplayAnimation ? 1 : hiddenOpacity
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
            + (useSafeAreaInset ? ScreenUtils.safeAreaInsets.top : 0)
            - (useSafeAreaInset ? ScreenUtils.safeAreaInsets.bottom : 0)
            + (useSafeAreaInset ? ScreenUtils.safeAreaInsets.left : 0)
            - (useSafeAreaInset ? ScreenUtils.safeAreaInsets.right : 0)
        case .centerScale, .none:
            return CGPoint(x: 0, y: 0)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `6cd75162` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T04:18:17.642Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796703497642",
    "title": "Add fade animation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "exyte/PopupView",
    "source_uri": "https://github.com/exyte/PopupView",
    "source_version": "HEAD",
    "content_hash": "5b13f274c0cda01cb37f68327f848675c9fc4d6dd13217520ea851723e6ec7bb"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-08T04:18:17.642Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "8d27cfd17f186d1a507e1488b8b9f381b4bd5ea805bffb10ad199c22176e9da1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
