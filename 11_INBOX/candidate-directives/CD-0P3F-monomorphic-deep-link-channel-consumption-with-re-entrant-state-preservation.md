# Candidate Directive: [CD-0P3F] Monomorphic Deep-Link Channel Consumption with Re-entrant State Preservation

<!-- PROVENANCE_START
{
  "source_repository": "komi-store-komi-store-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:35:22.043Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-komi-store-komi-store-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [komi-store-komi-store-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:35:22.043Z`  
> **Learning ID**: `LEARN-EVO-komi-store-komi-store-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:35:22.250Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797496522250",
    "title": "Monomorphic Deep-Link Channel Consumption with Re-entrant State Preservation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "komi-store-komi-store-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1101424842c9149a0a54806800bc1a0503ea4e279ad2cb03ea9cddaba1306422"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:35:22.250Z"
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
  "auth_token": "52a32e183f39b79275e29b1a649892160e9dab60fd54a6b68403f732f9b4d6b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
