# Candidate Directive: [CD-7YW5] test(ios): render every step of a flow page slide and check for gaps or seams (R

<!-- PROVENANCE_START
{
  "source_repository": "revenuecat-purchases-ios-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T21:32:31.068Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-revenuecat-purchases-ios-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [revenuecat-purchases-ios-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T21:32:31.068Z`  
> **Learning ID**: `LEARN-EVO-revenuecat-purchases-ios-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T21:32:31.195Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797629551194",
    "title": "test(ios): render every step of a flow page slide and check for gaps or seams (R",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "revenuecat-purchases-ios-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "41e7fd18e94c6fa818295858db7b7a75c462267f9fad38fd1278507d9835a71b"
  },
  "evidence_fingerprint": "NO_EVIDENCE",
  "dimensions": {
    "source_reliability": {
      "status": "FAIL",
      "score": 0,
      "tier": "UNTRUSTED_EXTERNAL",
      "findings": [
        "MISSING_SOURCE_URI: Knowledge has no source URL or locator"
      ],
      "details": [
        "Source is completely untraceable; origin cannot be verified."
      ]
    },
    "evidence_quality": {
      "status": "WARN",
      "score": 0.2,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [
        "NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records"
      ],
      "details": [
        "Claim is uncorroborated; relies solely on raw unverified source text."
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
        "Harvested/verified timestamp recorded: 2026-12-18T21:32:31.195Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "1f7f77c330318bb7108af4b33eba66dbd2eca1119e914405d5baa269d3fd81fb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
