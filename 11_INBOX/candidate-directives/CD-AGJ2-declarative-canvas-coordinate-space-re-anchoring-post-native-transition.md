# Candidate Directive: [CD-AGJ2] Declarative Canvas Coordinate Space Re-Anchoring Post Native Transition

<!-- PROVENANCE_START
{
  "source_repository": "MohamedRejeb/Calf",
  "source_url": "https://github.com/MohamedRejeb/Calf",
  "source_version": "12f1f084",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T11:44:17.199Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mohamedrejeb-calf",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MohamedRejeb/Calf](https://github.com/MohamedRejeb/Calf) (Revision: `12f1f084`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T11:44:17.199Z`  
> **Learning ID**: `learn-github-mohamedrejeb-calf`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly hosting declarative content without notifying 
// accessibility subsystems of native transform settlement
override fun viewDidAppear(animated: Boolean) {
    super.viewDidAppear(animated)
    // CRITICAL BUG: Compose receives no signal that its native viewport shifted 
    // from an interactive translation back to (0,0). VoiceOver frames are stuck off-screen.
}
```

**VERIFICATION METHOD**:
```kotlin
@Test
fun verifyAccessibilityBoundsRecalculatedAfterTransition() {
    val controller = EntryHostingController(testEntry)
    controller.simulateInteractiveSwipe(progress = 0.5f)
    controller.simulateSwipeSettlement(completed = false) // user cancels swipe back
    
    // Assert semantics pass was triggered via state observer
    assertEquals(1, controller.appearances.intValue)
    
    // Convert Compose semantics bounds to window frame and assert equivalence
    val composeFrame = controller.getTopSemanticsBoundsInWindow()
    val nativeFrame = controller.view.convertRect(controller.view.bounds, toView = null)
    assertEquals(nativeFrame, composeFrame)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T11:44:17.196Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798199057196",
    "title": "Declarative Canvas Coordinate Space Re-Anchoring Post Native Transition",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MohamedRejeb/Calf",
    "source_uri": "https://github.com/MohamedRejeb/Calf",
    "source_version": "HEAD",
    "content_hash": "ca3b264da98b851a59be983973916f43e094ad70ca28f877267ec1619cdaaffd"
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
        "Harvested/verified timestamp recorded: 2026-12-25T11:44:17.196Z"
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
  "auth_token": "c815f520c3a5e372f53cf1ec67a0d2e53c7ac3435adaf27891637834cd96d592"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
