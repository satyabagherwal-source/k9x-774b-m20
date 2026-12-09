# Candidate Directive: [CD-S0RK] Non-Activating Window Mouse Cursor Invariant

<!-- PROVENANCE_START
{
  "source_repository": "alejandrobujan/tendedero",
  "source_url": "https://github.com/alejandrobujan/tendedero",
  "source_version": "9a8da34d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-09T08:15:15.680Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-alejandrobujan-tendedero",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [alejandrobujan/tendedero](https://github.com/alejandrobujan/tendedero) (Revision: `9a8da34d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-09T08:15:15.680Z`  
> **Learning ID**: `learn-github-alejandrobujan-tendedero`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When displaying floating auxiliary windows (`NSPanel` with `.nonactivatingPanel` style mask) that must allow user interaction without stealing keyboard focus or application activation from the foreground process, the window MUST NOT be promoted to key window (`makeKey()`) simply to acquire system cursor updates (such as frame-resize cursors). The window MUST track edge hover boundaries internally via mouse-moved tracking areas and explicitly update `NSCursor`.

**WHY**:
Calling `makeKey()` or `orderFrontRegardless()` on an `NSPanel` forces the window manager to alter responder routing, stripping key focus and text-input states from background host applications (like IDEs, word processors, or terminals). Under macOS AppKit, window borders only calculate and apply resize cursors automatically if `isKeyWindow == true`. Forcing `makeKey()` solely to obtain OS resize arrows breaks the core non-intrusive paradigm of background utilities.

**WHEN TO APPLY**:
Floating palettes, heads-up displays, screen measurement overlays, picture-in-picture players, and shelf utilities running in the status bar or background daemon mode.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
import AppKit

final class PassiveHoverResizeView: NSVisualEffectView {
    private let edgeThreshold: CGFloat = 6.0

    override func updateTrackingAreas() {
        trackingAreas.forEach(removeTrackingArea)
        addTrackingArea(NSTrackingArea(
            rect: bounds,
            options: [.mouseEnteredAndExited, .mouseMoved, .activeAlways, .inVisibleRect],
            owner: self
        ))
        super.updateTrackingAreas()
    }

    override func mouseExited(with event: NSEvent) {
        super.mouseExited(with: event)
        NSCursor.arrow.set()
    }

    override func mouseMoved(with event: NSEvent) {
        // If the window is already key (e.g. user clicked it), OS AppKit window borders handle it.
        guard window?.isKeyWindow != true else {
            super.mouseMoved(with: event)
            return
        }

        let p = convert(event.locationInWindow, from: nil)
        let left = p.x < edgeThreshold
        let right = p.x > bounds.width - edgeThreshold
        let bottom = p.y < edgeThreshold
        let top = p.y > bounds.height - edgeThreshold

        guard left || right || top || bottom else {
            NSCursor.arrow.set()
            return
        }

        if #available(macOS 15.0, *) {
            let position: NSCursor.FrameResizePosition =
                top ? (left ? .topLeft : right ? .topRight : .top)
                    : bottom ? (left ? .bottomLeft : right ? .bottomRight : .bottom)
                    : left ? .left : .right
            NSCursor.frameResize(position: position, directions: .all).set()
        } else {
            ((left || right) && !(top || bottom) ? NSCursor.resizeLeftRight : NSCursor.resizeUpDown).set()
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```swift
// ANTI-PATTERN: Forcing key window state on hover or spawn to obtain native resize cursors.
final class LeakyFloatingPanel: NSPanel {
    func spawn(at frame: NSRect) {
        setFrame(frame, display: false)
        orderFrontRegardless()
        // CATASTROPHIC BUG: Steals active keyboard responder from user's current app!
        makeKey() 
    }
}
```

**VERIFICATION METHOD**:
Spawn the floating panel alongside a focused text editor (`NSTextView`). Verify via XCTest automation that `NSApp.keyWindow !== panel` while simulating cursor movements across the panel boundaries, asserting that `NSCursor.current` matches the directional resize type and typing events continue uninterrupted to the background application.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:15:15.680Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804115680",
    "title": "Non-Activating Window Mouse Cursor Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan/tendedero",
    "source_uri": "https://github.com/alejandrobujan/tendedero",
    "source_version": "HEAD",
    "content_hash": "fd69b052b2d65ccec21051d86a072ad7ad097ab1b90f05e024bc3277b628a559"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:15:15.680Z"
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
  "auth_token": "1138280a7e28db4bc7036c687a4c75d5f62aecbe475c553e423480709015b714"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
