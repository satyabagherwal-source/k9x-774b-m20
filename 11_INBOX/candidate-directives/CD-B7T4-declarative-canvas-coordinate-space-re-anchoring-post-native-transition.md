# Candidate Directive: [CD-B7T4] Declarative Canvas Coordinate Space Re-Anchoring Post Native Transition

<!-- PROVENANCE_START
{
  "source_repository": "mohamedrejeb-calf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T11:44:52.355Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mohamedrejeb-calf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mohamedrejeb-calf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T11:44:52.355Z`  
> **Learning ID**: `LEARN-EVO-mohamedrejeb-calf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When hosting a declarative canvas-driven UI framework (e.g., Compose Multiplatform, Flutter) inside a native imperative container (e.g., `UIViewController`, `Activity`), any gesture-driven or animated transition that displaces the host viewport MUST explicitly invalidate and force a recalculation of the declarative framework's accessibility and hit-test semantic bounds upon transition completion (`viewDidAppear` / `onWindowFocusChanged`).

**WHY**:
Declarative frameworks compute accessibility hit-boxes (`AccessibilityNodeInfo`, `UIAccessibilityElement`) using absolute window-space coordinates cached during the draw/layout pass. When a native gesture (such as an iOS interactive back-swipe or Android predictive back gesture) moves the native container, the underlying framework's layout engine does not observe internal layout mutations because its local bounds are unchanged. If the interactive gesture settles, the cached accessibility bounding boxes remain offset by the gesture translation distance, causing screen readers (VoiceOver, TalkBack) and automated accessibility test runners to query dead coordinates.

**WHEN TO APPLY**:
Apply in any multiplatform bridging architecture where a declarative rendering engine (Compose, Skia, Flutter) is contained within a native navigation controller (`UINavigationController`, `FragmentTransaction`, `UIPageViewController`) and supports interactive pop/swipe transitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// EntryHostingController.kt
internal class EntryHostingController(
    private val entryState: State<NavEntry>,
) : UIViewController(nibName = null, bundle = null) {

    // Mutation counter observed by Compose semantics pass
    private val appearances = mutableIntStateOf(0)

    override fun viewDidLoad() {
        super.viewDidLoad()
        val composeController = ComposeUIViewController {
            // Re-evaluates accessibility bounds whenever appearances changes
            Box(
                Modifier
                    .fillMaxSize()
                    .semantics { 
                        // Reading state registers a dependency in the semantics configuration pass
                        set(SemanticsPropertyKey("AppearanceEpoch"), appearances.intValue)
                    }
            ) {
                entryState.value.Content()
            }
        }
        addChildViewController(composeController)
        view.addSubview(composeController.view)
        composeController.didMoveToParentViewController(this)
    }

    override fun viewDidAppear(animated: Boolean) {
        super.viewDidAppear(animated)
        // FORCE SEMANTICS RE-EVALUATION:
        // Window-relative coordinates settled. Incrementing the state forces Compose
        // to re-read the semantics node and broadcast updated accessibility frames to UIKit.
        appearances.intValue++
    }
}
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T11:44:52.548Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798199092548",
    "title": "Declarative Canvas Coordinate Space Re-Anchoring Post Native Transition",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mohamedrejeb-calf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c15843fc7b728c0b0fb1328319dec48a9dbc2f58c82d9a6e0c2eb7914186075c"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-25T11:44:52.549Z"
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
  "auth_token": "ae839ebae869ae2f62b8414a9623582eb2023865644eb9d10b58dc7484a9168c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
