# Candidate Directive: [CD-ET0T] Guard Dynamic UI Loading Indicators Against Idle-State Visual Thrashing

<!-- PROVENANCE_START
{
  "source_repository": "amir1376-ab-download-manager-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T10:10:19.197Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-amir1376-ab-download-manager-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [amir1376-ab-download-manager-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T10:10:19.197Z`  
> **Learning ID**: `LEARN-EVO-amir1376-ab-download-manager-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T10:10:19.373Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797502219373",
    "title": "Guard Dynamic UI Loading Indicators Against Idle-State Visual Thrashing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "amir1376-ab-download-manager-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "01409f3d9a797233bf2243307e7be84d6925d20a6072010e26b3c46c99375446"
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
        "Harvested/verified timestamp recorded: 2026-12-17T10:10:19.373Z"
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
  "auth_token": "af4ef8c9a8e01b25b725b6af7930c9563aeb2a9c6ae121e09b59dfd4306fc735"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
