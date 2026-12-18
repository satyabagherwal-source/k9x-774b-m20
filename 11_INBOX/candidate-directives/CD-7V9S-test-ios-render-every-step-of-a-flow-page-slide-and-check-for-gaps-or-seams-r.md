# Candidate Directive: [CD-7V9S] test(ios): render every step of a flow page slide and check for gaps or seams (R

<!-- PROVENANCE_START
{
  "source_repository": "RevenueCat/purchases-ios",
  "source_url": "https://github.com/RevenueCat/purchases-ios",
  "source_version": "fc1cb6fb",
  "license": "MIT",
  "timestamp": "2026-12-18T21:32:26.513Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-revenuecat-purchases-ios",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [RevenueCat/purchases-ios](https://github.com/RevenueCat/purchases-ios) (Revision: `fc1cb6fb`).  
> **License**: MIT | **Timestamp**: `2026-12-18T21:32:26.513Z`  
> **Learning ID**: `learn-github-revenuecat-purchases-ios`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Tests/RevenueCatUITests/PaywallsV2/WorkflowPaywallViewTests.swift`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in RevenueCat/purchases-ios. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ceffdc5c`: test(ios): render every step of a flow page slide and check for gaps or seams (RevenueCat/purchases#437). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `Tests/RevenueCatUITests/PaywallsV2/WorkflowPaywallViewTests.swift`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
        let pages = Self.slidingPages(geometry: geometry, direction: .forward, progress: 0.5)
    /// Renders every step of a slide at the device's scale. Each pixel across the screen has to
    /// belong to one of the two pages: white is a gap, any other colour is a seam where both pages
    /// only partly cover a pixel. Covers the wide gap from side insets and the one-pixel seam from
    /// fractional offsets, whatever part of the page causes them.
    @MainActor
    func testSlidingPagesNeverShowAGapOrSeam() throws {
        let screens: [(name: String, width: CGFloat, safeArea: UIEdgeInsets, scale: CGFloat)] = [
            ("iPhone 17 portrait", 402, .zero, 3),
            ("2x portrait", 375, .zero, 2),
            ("landscape", Landscape.size.width, Landscape.symmetricSafeArea, 3),
            ("landscape, one side inset", Landscape.size.width, Landscape.asymmetricSafeArea, 3)
        ]
        let directions: [WorkflowPageTransitionState<String>.Direction] = [.forward, .back]
        // Only a horizontal strip matters, so keep the window short to render fast. Much shorter
        // and the hosting controller draws nothing.
        let height: CGFloat = 200
        let o
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
        var state = WorkflowPageTransitionState(currentPage: "step_a")
        state.beginTransition(to: "step_b", direction: .forward)
        var outgoing = state.translation(for: .outgoing, geometry: geometry)
        var incoming = state.translation(for: .current, geometry: geometry)
        outgoing.animatableData = 0.5
        incoming.animatableData = 0.5

        let pages = ZStack {
            Color.clear
                .background(Color(red: 34.0 / 255, green: 0, blue: 0).ignoresSafeArea())
                .workflowPageSlide(geometry: geometry, translation: incoming, isHidden: false)
            Color.clear
                .background(Color(red: 0, green: 0, blue: 1).ignoresSafeArea())
                .workflowPageSlide(geometry: geometry, translation: outgoing, isHidden: false)
        }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ceffdc5c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T21:32:26.511Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797629546511",
    "title": "test(ios): render every step of a flow page slide and check for gaps or seams (R",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "RevenueCat/purchases-ios",
    "source_uri": "https://github.com/RevenueCat/purchases-ios",
    "source_version": "HEAD",
    "content_hash": "0c371808045cdca8e30768683ed2ffca9ec4ffdff2fbd94565ec4a44a69e3d35"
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
        "Harvested/verified timestamp recorded: 2026-12-18T21:32:26.511Z"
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
  "auth_token": "cf7b1908bb72ec90bb90a0e4d0969724daf25b7f69456abc1c20b317b0d6cfa0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
