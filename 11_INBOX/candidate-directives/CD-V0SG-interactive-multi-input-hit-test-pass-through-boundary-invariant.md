# Candidate Directive: [CD-V0SG] Interactive Multi-Input Hit-Test Pass-Through Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan-tendedero-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:35.523Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-alejandrobujan-tendedero-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan-tendedero-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:35.523Z`  
> **Learning ID**: `LEARN-EVO-alejandrobujan-tendedero-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an overlay or shelf panel spans the width of the display but contains segmented, interactive cards with empty gaps or variable-geometry hot zones, hit-testing MUST NOT compute the bounding envelope as an unconditional geometric union across an entire coordinate axis (e.g., treating any mouse event within $[Y_{\min}, Y_{\max}]$ as an interception). Hit-testing MUST compute exact disjoint polygon/rect intersections and drop non-visible, off-screen, or scrolled-out elements from the active hit-test array.

**WHY**:
Treating an axis band (such as screen width $\times$ shelf height) as solid swallows all underlying mouse events. Users are unable to click underlying browser tabs, window control widgets, or menu items located behind the visually empty spaces between items. Furthermore, keeping scrolled-out elements inside the hit rect collection causes occluded or invisible items to intercept clicks intended for top-level visible items.

**WHEN TO APPLY**:
Transparent overlays, floating action bars, menu bar extensions, and desktop widgets with variable capacity or scrolling views.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import AppKit

final class PreciseHitTestContainerView: NSView {
    /// Active interactive card frames in window coordinate space.
    var visibleCardRects: [CGRect] = []
    private let hitPadding: CGFloat = 4.0

    override func hitTest(_ point: NSPoint) -> NSView? {
        // INVARIANT: Do NOT check just 'bounds.contains(point)'.
        // Only intercept if the cursor is within an active, visible card (+ optional padding).
        let isOverInteractiveCard = visibleCardRects.contains { rect in
            rect.insetBy(dx: -hitPadding, dy: -hitPadding).contains(point)
        }

        if isOverInteractiveCard {
            return super.hitTest(point)
        }

        // Return nil to allow WindowServer to pass the event directly to windows beneath.
        return nil
    }

    /// Prune rects that have scrolled off-screen before feeding the hit-test structure
    func updateVisibleRects(cards: [(frame: CGRect, isScrolledOff: Bool)]) {
        self.visibleCardRects = cards.compactMap { item in
            guard !item.isScrolledOff, bounds.intersects(item.frame) else { return nil }
            return item.frame
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Bounding box band approximation across the screen width.
override func hitTest(_ point: NSPoint) -> NSView? {
    // Treats the entire horizontal strip as opaque if any item exists!
    let minY = visibleCards.map(\.frame.minY).min() ?? 0

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:35.680Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804255680",
    "title": "Interactive Multi-Input Hit-Test Pass-Through Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan-tendedero-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1ff07cf516fda8dd2938a0cc8ea70bac449e67ca2222f9998b431b9d57129268"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:35.680Z"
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
  "auth_token": "15809cbe789d111002d6e51e132b26c7ae541f37fde514cc9fe753e65834295a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
