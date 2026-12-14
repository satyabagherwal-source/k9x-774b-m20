# Candidate Directive: [CD-Q28F] Off-Screen Composition Pre-Positioning Invariant

<!-- PROVENANCE_START
{
  "source_repository": "CrossPaste/crosspaste-desktop",
  "source_url": "https://github.com/CrossPaste/crosspaste-desktop",
  "source_version": "e5bdf252",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-14T09:04:04.815Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crosspaste-crosspaste-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop) (Revision: `e5bdf252`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-14T09:04:04.815Z`  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
Window(
    visible = searchWindowInfo.show,
    state = windowState, // Initial position is (0,0) or last uncalculated state
) {
    LaunchedEffect(searchWindowInfo.show) {
        // Runs AFTER first frame paint! Native window flashes at basePosition!
        windowState.position = calculateOffscreenPosition()
    }
}
```

**VERIFICATION METHOD**:
Headless/Unit verification asserting that `computeSearchWindowPosition` returns zero offset when `enableAnimation = false`, regardless of `animatedProgress`:
```kotlin
@Test
fun testZeroOffsetWhenAnimationDisabled() {
    val base = WindowPosition(100.dp, 200.dp)
    val pos = computeSearchWindowPosition(base, 300.dp, enableAnimation = false, animatedProgress = 0.5f)
    assertEquals(200.dp, pos.y)
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:04:04.815Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797239044815",
    "title": "Off-Screen Composition Pre-Positioning Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "CrossPaste/crosspaste-desktop",
    "source_uri": "https://github.com/CrossPaste/crosspaste-desktop",
    "source_version": "HEAD",
    "content_hash": "271aa083d4098e000a99a310483c88c5303fe795e47f8196f4380f555dd5b432"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:04:04.815Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "b67717820dcd2d4f3a7dcfbb569b8501319fec9728ae3864c397aa6a978c2044"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
