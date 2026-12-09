# Candidate Directive: [CD-V0SG] Non-Activating Window Mouse Cursor Invariant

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:35.679Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804255679",
    "title": "Non-Activating Window Mouse Cursor Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "alejandrobujan-tendedero-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6c11409609aedd49024e21b544bd254179f4d6e88502156b2e855b02eeb6e7ec"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:35.679Z"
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
  "auth_token": "5a43963dd01e080b14e20fcc952f212bb05b4bc6193cb06e8b67187927d79758"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
