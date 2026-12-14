# Candidate Directive: [CD-S0C1] Off-Screen Composition Pre-Positioning Invariant

<!-- PROVENANCE_START
{
  "source_repository": "crosspaste-crosspaste-desktop-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:05:35.485Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-crosspaste-crosspaste-desktop-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [crosspaste-crosspaste-desktop-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:05:35.485Z`  
> **Learning ID**: `LEARN-EVO-crosspaste-crosspaste-desktop-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When displaying an animated or newly created floating native desktop window (overlay, drawer, search HUD), the window position MUST be computed and applied synchronously within composition memory before the window manager receives native visibility. If animations are disabled, the spatial offset MUST be synchronously zeroed on frame 0. Never rely on an asynchronous animation effect or delayed layout pass to shift the window from an initial default position (such as screen center or top-left) to its target position.

**WHY**:
Native OS window managers (especially macOS Cocoa/AppKit when reclaiming dormant surfaces, and Windows DWM) repaint immediately upon `window.isVisible = true`. If position calculations depend on asynchronous coroutines or `animate*AsState` interpolation ticks, the window is drawn for 1–2 frames at its un-offset base position before snapping to the correct animated start or docked coordinate, producing a visible "white flash" or spatial jump.

**WHEN TO APPLY**:
Desktop multi-platform window management (Compose Multiplatform, Electron, JavaFX, AppKit/Win32 bridges) managing borderless, utility, HUD, or popup panels.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Derived from com.crosspaste.ui.SearchWindow.kt
internal fun computeSearchWindowPosition(
    basePosition: WindowPosition,
    windowHeight: Dp,
    enableAnimation: Boolean,
    animatedProgress: Float,
): WindowPosition {
    val offset = if (enableAnimation) windowHeight * animatedProgress else 0.dp
    return WindowPosition(
        x = basePosition.x,
        y = basePosition.y + offset,
    )
}

// In the Composable root:
val enableSearchWindowAnimation = config.enableSearchWindowAnimation
val animatedProgress by animateFloatAsState(
    targetValue = if (searchWindowInfo.show) 0f else 1f,
    animationSpec = if (enableSearchWindowAnimation) tween(durationMillis = 150) else snap(),
)
val effectiveAnimationProgress = if (enableSearchWindowAnimation) animatedProgress else 0f

// Compute position synchronously during composition BEFORE rendering
remember(searchWindowInfo, enableSearchWindowAnimation, effectiveAnimationProgress, appSizeValue) {
    windowState.placement = searchWindowInfo.state.placement
    windowState.size = searchWindowInfo.state.size
    windowState.position = computeSearchWindowPosition(
        basePosition = searchWindowInfo.state.position,
        windowHeight = appSizeValue.sideSearchWindowHeight.toWindowUnits(),
        enableAnimation = enableSearchWindowAnimation,
        animatedProgress = effectiveAnimationProgress,
    )
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Moving the window inside an asynchronous side-effect

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:05:35.665Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239135665",
    "title": "Off-Screen Composition Pre-Positioning Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "crosspaste-crosspaste-desktop-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c5b90e46ac356ae5c69ff7e27a2fd8e47417e93320ef8c03589127693e149a13"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:05:35.665Z"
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
  "auth_token": "0ea7f00d3429ec4ab1f74990856153c0b9d5ab56ec54c47c69255851caadca5a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
