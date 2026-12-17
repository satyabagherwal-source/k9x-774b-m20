# Candidate Directive: [CD-Z03P] Monomorphic Deep-Link Channel Consumption with Re-entrant State Preservation

<!-- PROVENANCE_START
{
  "source_repository": "komi-store/komi-store",
  "source_url": "https://github.com/komi-store/komi-store",
  "source_version": "efda5302",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T08:34:03.205Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-komi-store-komi-store",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store/komi-store](https://github.com/komi-store/komi-store) (Revision: `efda5302`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T08:34:03.205Z`  
> **Learning ID**: `learn-github-komi-store-komi-store`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching asynchronous system deep links, notifications, or global desktop toolbar shortcuts into a navigation router via coroutine channels or shared flows, the consuming event-loop observer MUST:
1. Consume the incoming URI and mark it consumed (`onDeepLinkConsumed()`) in an atomic finally/guaranteed completion block.
2. Verify the identity of the current back-stack route before dispatching navigation actions.
3. Apply `launchSingleTop = true` with explicit backstack anchoring (`popUpTo(Anchor) { saveState = true }; restoreState = true`) to prevent recursive backstack duplication.

**WHY**:
Desktop and mobile applications receiving external IPC events (tray clicks, OS protocol schemes `komi://`, file-open associations) can flood the event channel faster than Compose transitions render. Without atomic consumption and current-screen comparison, duplicate route pushes occur, re-creating view models, triggering redundant API network calls, losing scroll state, and causing UI navigation backstack desynchronization.

**WHEN TO APPLY**:
All Compose Navigation hosts handling external navigation events (deep links, external push intents, desktop menu actions).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified from zed.rainxch.githubstore.utils.HandleDesktopToolbarDeeplinks.kt
@Composable
fun HandleDesktopToolbarDeeplinks(
    deepLinkUris: ReceiveChannel<String>,
    onDeepLinkConsumed: () -> Unit,
    navController: NavHostController,
) {
    LaunchedEffect(deepLinkUris) {
        for (uri in deepLinkUris) {
            try {
                val currentScreen = navController.currentBackStackEntry.getCurrentScreen()
                when (val destination = DeepLinkParser.parse(uri)) {
                    is DeepLinkDestination.Repository -> {
                        navController.navigate(
                            GithubStoreGraph.DetailsScreen(
                                owner = destination.owner,
                                repo = destination.repo,
                            )
                        )
                    }
                    DeepLinkDestination.Search -> {
                        if (currentScreen !is GithubStoreGraph.SearchScreen) {
                            navController.navigate(GithubStoreGraph.SearchScreen()) {
                                popUpTo(GithubStoreGraph.ExploreScreen) {
                                    saveState = true
                                }
                                launchSingleTop = true
                                restoreState = true
                            }
                        }
                    }
                    DeepLinkDestination.None -> { /* No-op */ }
                }
            } finally {
                // Guaranteed consumption prevents channel backpressure deadlocks
                onDeepLinkConsumed()
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Consuming channels without screen verification or backstack protection
@Composable
fun UnsafeDeeplinkHandler(deepLinkUris: ReceiveChannel<String>, navController: NavHostController) {
    LaunchedEffect(Unit) {
        for (uri in deepLinkUris) {
            val destination = DeepLinkParser.parse(uri)
            // VIOLATION: Unconditional navigation pushes identical destinations over and over,
            // corrupts the backstack, leaks screen state, and drops onDeepLinkConsumed callback.
            navController.navigate(destination.toRoute())
        }
    }
}
```

**VERIFICATION METHOD**:
Implement a navigation test with a `Channel<String>(Channel.UNLIMITED)`:
1. Feed 10 identical `komi://search` deep links into the channel.
2. Assert that `navController.currentBackStackEntry` has exactly one `SearchScreen` entry.
3. Assert that `onDeepLinkConsumed` was invoked exactly 10 times.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:34:03.204Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496443204",
    "title": "Monomorphic Deep-Link Channel Consumption with Re-entrant State Preservation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store/komi-store",
    "source_uri": "https://github.com/komi-store/komi-store",
    "source_version": "HEAD",
    "content_hash": "eb071026f7db4e0025907fbf1ca2cd7e55d60a15ed70ccd64ebb0b9acf25e96d"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:34:03.204Z"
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
  "auth_token": "0c7898faaf8f46b6702ccfcc4dc6e612575b2533e3ad04b09131dcbb3e55c576"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
