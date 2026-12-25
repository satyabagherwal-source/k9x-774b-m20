# Candidate Directive: [CD-AGJ3] Native Dynamic Blur Surface Inversion via Viewport Pinning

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
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When an imperative container platform provides optical blur effects (e.g., iOS scroll-edge effects, Windows Acrylic) that sample specifically from visual layers positioned *behind* an active scrolling viewport, an embedded foreign rendering engine MUST NOT sit as a background sibling to the scroll coordinator. The foreign rendering view MUST be reparented *inside* the native scroll hierarchy at index 0, and its internal frame coordinates MUST be locked to the scrolling container's dynamic bounds via inverse translation during every layout and offset mutation pass.

**WHY**:
Modern platform scroll-edge effects (e.g., iOS 26 Liquid Glass navigation bars) blur the elements directly within the scroll container and blend the blurred texture with what is structurally behind the scroll view's content. If the foreign rendering engine (Compose view) is stacked as a sibling underneath the dummy scroll view, the native blur mechanism detects no content inside the scroll hierarchy, samples the sibling, and re-renders the underlying content over its own blur, eliminating readability and causing rendering artifacts. Reparenting the foreign view inside the scroll view allows the native compositor to blur it; locking its frame to `bounds` via `setFrame(bounds)` prevents the content from actually moving twice.

**WHEN TO APPLY**:
Hybrid UI architectures on desktop or mobile (iOS, macOS, Windows) where native UI controls (toolbars, navigation bars, glass headers) sample visual content from an underlying scroll view hierarchy to compute real-time vibrancy or blur.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// MirrorScrollView.kt
private class MirrorScrollView(
    private val onSafeAreaInsetsChange: () -> Unit,
) : UIScrollView(frame = CGRectZero.readValue()) {
    
    private var heldContent: UIView? = null

    fun hold(content: UIView) {
        if (heldContent === content) return
        heldContent = content
        
        // Allow gestures to pass through to the held declarative canvas
        userInteractionEnabled = true
        scrollEnabled = false
        scrollsToTop = false
        
        // Insert as root content child so platform blur filters can sample it
        insertSubview(content, atIndex = 0)
        keepContentInPlace()
    }

    /**
     * Invariant: `bounds.origin` changes whenever contentOffset shifts.
     * By setting `frame = bounds`, the content's origin in the coordinate system of 
     * this scroll view shifts exactly by `(contentOffset.x, contentOffset.y)`, 
     * cancelling visual displacement and keeping it perfectly static on screen.
     */
    fun keepContentInPlace() {
        heldContent?.setFrame(bounds)
    }

    override fun layoutSubviews() {
        super.layoutSubviews()
        keepContentInPlace()
    }

    override fun safeAreaInsetsDidChange() {
        super.safeAreaInsetsDidChange()
        onSafeAreaInsetsChange()
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Placing foreign content behind the scroll mirror
fun setupFaultyHierarchy(host: UIViewController, composeView: UIView, mirror: UIScrollView) {
    host.view.addSubview(composeView) // Sibling 0 (Below)
    host.view.addSubview(mirror)      // Sibling 1 (Above)
    // CRITICAL FAILURE: The platform blur engine samples behind the mirror,
    // finds composeView, and projects an un-obscured copy over the blur surface.
}
```

**VERIFICATION METHOD**:
```kotlin
@Test
fun verifyHeldContentScreenFrameRemainsStationaryDuringScroll() {
    val mirror = MirrorScrollView {}
    val contentView = UIView(frame = CGRectMake(0.0, 0.0, 390.0, 844.0))
    mirror.hold(contentView)
    
    val initialScreenFrame = contentView.convertRect(contentView.bounds, toView = null)
    
    // Simulate scroll offset change driven by Compose
    mirror.setContentOffset(CGPointMake(0.0, 150.0), animated = false)
    mirror.keepContentInPlace()
    
    val postScrollScreenFrame = contentView.convertRect(contentView.bounds, toView = null)
    assertEquals(initialScreenFrame, postScrollScreenFrame, "Content must not move on screen")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T11:44:17.199Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798199057199",
    "title": "Native Dynamic Blur Surface Inversion via Viewport Pinning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MohamedRejeb/Calf",
    "source_uri": "https://github.com/MohamedRejeb/Calf",
    "source_version": "HEAD",
    "content_hash": "868c1e8ee36293dfa25c53b820b3b29312ba8603f88f63e0e001dfe2502c304e"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T11:44:17.199Z"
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
  "auth_token": "5f8506c80c4564b0cf68537ec848b0df0d86c7967ab5cda268b90b78e8b74d5a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
