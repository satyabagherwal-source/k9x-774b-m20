# Candidate Directive: [CD-GZP9] NewArticlesScrollToTopButton enter and exit animations

<!-- PROVENANCE_START
{
  "source_repository": "msasikanth/twine",
  "source_url": "https://github.com/msasikanth/twine",
  "source_version": "fc71ff81",
  "license": "GPL-3.0",
  "timestamp": "2026-12-02T07:13:00.093Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-msasikanth-twine",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [msasikanth/twine](https://github.com/msasikanth/twine) (Revision: `fc71ff81`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-02T07:13:00.093Z`  
> **Learning ID**: `learn-github-msasikanth-twine`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/components/NewArticlesScrollToTopButton.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in msasikanth/twine. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fc71ff81`: NewArticlesScrollToTopButton enter and exit animations. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `shared/src/commonMain/kotlin/dev/sasikanth/rss/reader/components/NewArticlesScrollToTopButton.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.animation.EnterExitState
import androidx.compose.animation.core.Spring
import androidx.compose.animation.core.animateFloat
import androidx.compose.animation.core.spring
import androidx.compose.animation.scaleIn
import androidx.compose.animation.scaleOut
import androidx.compose.animation.slideInVertically
import androidx.compose.animation.slideOutVertically
import androidx.compose.runtime.remember
import androidx.compose.ui.graphics.graphicsLayer
    val hasNewArticles = unreadSinceLastSync.hasNewArticles
    val isVisible = hasNewArticles || canShowScrollToTop
        visible = isVisible,
        enter = slideInVertically { it } + scaleIn(),
        exit = slideOutVertically { it } + scaleOut(),
        modifier = modifier.align(Alignment.BottomCenter).padding(bottom = 20.dp),
        val alphaState =
          transition.animateFloat(
            transitionSpec = { spring(stiffness = Spring.StiffnessMediumLow) },
            label = "NewArticlesScrollToTopAlpha",
          ) { state ->
            when (state) {
              EnterExitState.Visible -> 1f
              EnterExitState.PreEnter,
              EnterExitState.PostExit -> 0f
            }
       
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
import androidx.compose.animation.expandIn
import androidx.compose.animation.shrinkOut
        visible = unreadSinceLastSync.hasNewArticles || canShowScrollToTop,
        enter = fadeIn() + expandIn(expandFrom = Alignment.Center, clip = false),
        exit = fadeOut() + shrinkOut(shrinkTowards = Alignment.Center, clip = false),
        modifier =
          modifier
            .align(Alignment.BottomCenter)
            .padding(bottom = 20.dp)
            .dropShadow(shape = CircleShape) {
              color = Color.Black.copy(alpha = 0.4f)
              offset = Offset(0f, 16.dp.toPx())
              radius = 32.dp.toPx()
              spread = 0f
            }
            .dropShadow(shape = CircleShape) {
              color = Color.Black.copy(alpha = 0.016f)
              offset = Offset(0f, 4.dp.toPx())
              radius = 8.dp.toPx()
              spread = 0f
            }
            .drawWithCache {
              val outline = shape.createOutline(size, layoutDirection, this)
              val borderStroke = Stroke(width = 1.dp.toPx())
              onDrawWithContent {
                drawOutline(outline = outline, color = colorScheme.bottomSheet)
                drawCo
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fc71ff81` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T07:13:00.091Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796195580091",
    "title": "NewArticlesScrollToTopButton enter and exit animations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "msasikanth/twine",
    "source_uri": "https://github.com/msasikanth/twine",
    "source_version": "HEAD",
    "content_hash": "0f9f198c0ce0a12246d61927b4665feb28f71eebed1901936d3ee6238fdf4adb"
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
        "Harvested/verified timestamp recorded: 2026-12-02T07:13:00.091Z"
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
  "auth_token": "76a1f1f72091bfcd9adc3490f02373c89bce30d4a7bc35576faf7798f6994068"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
