# Candidate Directive: [CD-MIND] Window Detachment Guard for Deferred Native Animations

<!-- PROVENANCE_START
{
  "source_repository": "lottie-react-native-lottie-react-native-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T10:01:41.184Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lottie-react-native-lottie-react-native-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lottie-react-native-lottie-react-native-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T10:01:41.184Z`  
> **Learning ID**: `LEARN-EVO-lottie-react-native-lottie-react-native-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Native animation playback commands (`playAnimation()`, `resumeAnimation()`) targeting hardware-accelerated views MUST NOT be invoked immediately if the view has not yet attached to an active window (`ViewCompat.isAttachedToWindow(view) == false`). The invocation MUST be deferred via an `OnAttachStateChangeListener` and the listener MUST immediately deregister itself on attachment.

**WHY**:
Triggering hardware-backed animators or Choreographer frame subscriptions on detached Android views causes silent failures, incorrect zero-dimension viewport calculations, or leaks where the animator runs in headless memory without rendering to any surface. Furthermore, if the view is added to a recycling container (e.g., RecyclerView, FlatList) and detached before attachment finishes, failing to clean up attach listeners leaks the view reference via the parent's listener array.

**WHEN TO APPLY**:
Android UI libraries wrapping animator classes (`ValueAnimator`, `LottieDrawable`, `SurfaceView`) receiving imperative RPC-style bridge commands from JavaScript or declarative UI managers.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// packages/core/android/src/main/java/com/airbnb/android/react/lottie/LottieAnimationViewManagerImpl.kt
Handler(Looper.getMainLooper()).post {
    if (ViewCompat.isAttachedToWindow(view)) {
        if (withCustomFrames) {
            view.playAnimation()
        } else {
            view.resumeAnimation()
        }
    } else {
        view.addOnAttachStateChangeListener(object : OnAttachStateChangeListener {
            override fun onViewAttachedToWindow(v: View) {
                val listenerView = v as LottieAnimationView
                if (withCustomFrames) {
                    listenerView.playAnimation()
                } else {
                    listenerView.resumeAnimation()
                }
                // CRITICAL: Prevent duplicate execution and memory leaks
                listenerView.removeOnAttachStateChangeListener(this)
            }

            override fun onViewDetachedFromWindow(v: View) {
                val listenerView = v as LottieAnimationView
                // Clean up if destroyed before ever attaching
                listenerView.removeOnAttachStateChangeListener(this)
            }
        })
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// DEFECT: Blind execution without window verification
Handler(Looper.getMainLooper()).post {
    // Fails silently if view is currently in layout queue or detached in FlatList
    view.playAnimation()
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:01:41.353Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798192901353",
    "title": "Window Detachment Guard for Deferred Native Animations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lottie-react-native-lottie-react-native-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "015098ec4d764e643ac31e4446625e9b066c4b9c2c28aa07165830a98e0c486b"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:01:41.353Z"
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
  "auth_token": "7cfa7fc2bb599f9435532b98ca0f33bef64db25d08f30a1f692bea3aae4273b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
