# Candidate Directive: [CD-S0RL] Interactive Multi-Input Hit-Test Pass-Through Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan/tendedero",
  "source_url": "https://github.com/alejandrobujan/tendedero",
  "source_version": "9a8da34d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T08:15:15.681Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alejandrobujan-tendedero",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan/tendedero](https://github.com/alejandrobujan/tendedero) (Revision: `9a8da34d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T08:15:15.681Z`  
> **Learning ID**: `learn-github-alejandrobujan-tendedero`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    let maxY = visibleCards.map(\.frame.maxY).max() ?? 0
    if point.y >= minY && point.y <= maxY {
        return super.hitTest(point) // Blocks clicks between cards and on empty sides!
    }
    return nil
}
```

**VERIFICATION METHOD**:
Simulate an AppKit mouse click event at coordinates $(X_{\text{gap}}, Y_{\text{shelf}})$ where $X_{\text{gap}}$ is between two cards. Assert that `view.hitTest(point) == nil` and that underlying window targets receive `NSEvent.EventType.leftMouseDown`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:15.681Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804115681",
    "title": "Interactive Multi-Input Hit-Test Pass-Through Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan/tendedero",
    "source_uri": "https://github.com/alejandrobujan/tendedero",
    "source_version": "HEAD",
    "content_hash": "3f9b172aa0c3ec29508f0ee644a1aa79a165190303097982c2e558f89a304031"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:15.681Z"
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
  "auth_token": "18361115fa46bb2e32dc87dd1be98827518040d13614ad42062784d5fb9d3a0d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
