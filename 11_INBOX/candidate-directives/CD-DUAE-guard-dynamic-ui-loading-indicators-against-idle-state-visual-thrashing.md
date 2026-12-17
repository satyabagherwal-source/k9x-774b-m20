# Candidate Directive: [CD-DUAE] Guard Dynamic UI Loading Indicators Against Idle-State Visual Thrashing

<!-- PROVENANCE_START
{
  "source_repository": "amir1376/ab-download-manager",
  "source_url": "https://github.com/amir1376/ab-download-manager",
  "source_version": "7d7c9362",
  "license": "Apache-2.0",
  "timestamp": "2026-12-17T10:09:34.358Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-amir1376-ab-download-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376/ab-download-manager](https://github.com/amir1376/ab-download-manager) (Revision: `7d7c9362`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-17T10:09:34.358Z`  
> **Learning ID**: `learn-github-amir1376-ab-download-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Dynamic UI loading indicators, animated spinners, and ticking loaders MUST NOT be rendered based solely on structural state existence (e.g., `Status.Waiting`). They MUST be guarded by an explicit operational phase flag (e.g., `isOperationStarted && status is Waiting`).

**WHY**:
In asynchronous queuing pipelines, items placed into a queue transition into an idle/waiting state (`Status.Waiting`) long before the operational loop begins execution. Displaying animated loaders on pending tasks before the underlying task scheduler actually starts conveys the false premise that work is currently in progress, leads to unnecessary GPU frame rendering cycles across large lists, and breaks visual determinism.

**WHEN TO APPLY**:
Any reactive UI layer (Compose, React, Svelte, Flutter) rendering state machines where tasks have an idle queued state distinct from an active executing state.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// UI Presentation Component: Compose Multiplatform
@Composable
fun RenderWaitingStatus(isCheckingStarted: Boolean) {
    Row(verticalAlignment = Alignment.CenterVertically) {
        val dotLoading = rememberDotLoading() // Holds animation clock state
        val baseText = myStringResource(Res.string.waiting)
        
        // Append dynamic animation ONLY when background runner is explicitly active
        val text = if (isCheckingStarted) {
            "$baseText $dotLoading"
        } else {
            baseText
        }
        SimpleText(text)
    }
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Unconditionally attaching dynamic animation to static waiting states
@Composable
fun RenderWaitingStatus() {
    Row {
        // Animation runs immediately upon mounting even if queue is stopped/paused
        SimpleText("${myStringResource(Res.string.waiting)} ${rememberDotLoading()}")
    }
}
```

**VERIFICATION METHOD**:
Validate via Compose UI Test by asserting the textual composition and animation clock registration under both initialized and uninitialized engine states:
```kotlin
@Test
fun `verify waiting status does not trigger animation when engine is idle`() = runComposeUiTest {
    setContent {
        RenderWaitingStatus(isCheckingStarted = false)
    }
    onNodeWithText("Waiting").assertExists()
    // Verify that frame clock is not forced to tick continuously by the dot loader
    assertEquals(0, getRegisteredInfiniteAnimationCount())
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:09:34.358Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502174358",
    "title": "Guard Dynamic UI Loading Indicators Against Idle-State Visual Thrashing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376/ab-download-manager",
    "source_uri": "https://github.com/amir1376/ab-download-manager",
    "source_version": "HEAD",
    "content_hash": "ecc9a73b615ab099582f11a6b5fc7543c56d18a5e781cd007ae31186f43f94b5"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:09:34.358Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "bf8ec40c8e11c73ff92e11e924841aa0e70a4f9236c49b0db133fdac39a28744"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
