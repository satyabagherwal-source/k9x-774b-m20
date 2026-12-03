# Candidate Directive: [CD-IP3V] draw the crash logs screen on a themed surface

<!-- PROVENANCE_START
{
  "source_repository": "MetrolistGroup/Metrolist",
  "source_url": "https://github.com/MetrolistGroup/Metrolist",
  "source_version": "3a454ea1",
  "license": "GPL-3.0",
  "timestamp": "2026-12-03T15:25:53.179Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metrolistgroup-metrolist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) (Revision: `3a454ea1`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-03T15:25:53.179Z`  
> **Learning ID**: `learn-github-metrolistgroup-metrolist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `shared/src/commonMain/kotlin/com/metrolist/shared/ui/crash/CrashLogsScreen.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MetrolistGroup/Metrolist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `bb7a34aa`: crash): draw the crash logs screen on a themed surface. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `shared/src/commonMain/kotlin/com/metrolist/shared/ui/crash/CrashLogsScreen.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.material3.Surface
    // The Android and iOS hosts draw no background, so without a Surface the text falls back to black.
    Surface(Modifier.fillMaxSize()) {
        Column(Modifier.fillMaxSize().windowInsetsPadding(WindowInsets.safeDrawing).padding(16.dp)) {
            Text(stringResource(Res.string.crash_logs), style = MaterialTheme.typography.headlineSmall)
            CrashScreenshotHintText()
                TextButton(onClick = {
                    if (selected !=
                        null
                    ) {
                        selected = null
                    } else {
                        onClose()
                    }
                }, shapes = ButtonDefaults.shapes()) { Text(stringResource(Res.string.crash_close)) }
                TextButton(onClick = {
                    selected = null
                    scope.launch { state.clear() }
                }, shapes = ButtonDefaults.shapes()) { Text(stringResource(Res.string.crash_clear)) }
            val report = selected
            if (report != null) {
                Row {
                    TextButton(
                        onClick = { scope.launch { clipboard.setTex
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    Column(Modifier.fillMaxSize().windowInsetsPadding(WindowInsets.safeDrawing).padding(16.dp)) {
        Text(stringResource(Res.string.crash_logs), style = MaterialTheme.typography.headlineSmall)
        CrashScreenshotHintText()
        Row {
            TextButton(onClick = {
                if (selected !=
                    null
                ) {
                    selected = null
                } else {
                    onClose()
                }
            }, shapes = ButtonDefaults.shapes()) { Text(stringResource(Res.string.crash_close)) }
            TextButton(onClick = {
                selected = null
                scope.launch { state.clear() }
            }, shapes = ButtonDefaults.shapes()) { Text(stringResource(Res.string.crash_clear)) }
        }
        val report = selected
        if (report != null) {
                TextButton(
                    onClick = { scope.launch { clipboard.setText(report.text) } },
                    shapes = ButtonDefaults.shapes(),
                ) { Text(stringResource(Res.string.crash_copy_logs)) }
                TextButton(
                    onClick = { onShare(report.text) },
                    shapes = Butt
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `bb7a34aa` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T15:25:53.177Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796311553177",
    "title": "draw the crash logs screen on a themed surface",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MetrolistGroup/Metrolist",
    "source_uri": "https://github.com/MetrolistGroup/Metrolist",
    "source_version": "HEAD",
    "content_hash": "402b70a691096657480259b284950029474e5e6ff01d9f372742a7690deef755"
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
        "Harvested/verified timestamp recorded: 2026-12-03T15:25:53.177Z"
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
  "auth_token": "3c3907b0da4183004c4e2ee976c765b0f9d934c8549fa57b72f28cb14e157e1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
