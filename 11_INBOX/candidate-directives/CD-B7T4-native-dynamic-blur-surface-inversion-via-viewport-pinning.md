# Candidate Directive: [CD-B7T4] Native Dynamic Blur Surface Inversion via Viewport Pinning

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T11:44:52.552Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798199092552",
    "title": "Native Dynamic Blur Surface Inversion via Viewport Pinning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mohamedrejeb-calf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8350006e50b3bbf8acabbe96f59aae8509762956c1b46088ef847849d5f1976f"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T11:44:52.552Z"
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
  "auth_token": "4848e5601a027028ca5da929c6a19453a30cee280c7c27b46a72ad617b3609c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
