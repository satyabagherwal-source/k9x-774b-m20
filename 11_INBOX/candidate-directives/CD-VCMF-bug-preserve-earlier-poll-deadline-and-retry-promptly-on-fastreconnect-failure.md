# Candidate Directive: [CD-VCMF] :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure

<!-- PROVENANCE_START
{
  "source_repository": "CrossPaste/crosspaste-desktop",
  "source_url": "https://github.com/CrossPaste/crosspaste-desktop",
  "source_version": "75656821",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-04T18:11:21.640Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-crosspaste-crosspaste-desktop",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [CrossPaste/crosspaste-desktop](https://github.com/CrossPaste/crosspaste-desktop) (Revision: `75656821`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-04T18:11:21.640Z`  
> **Learning ID**: `learn-github-crosspaste-crosspaste-desktop`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncHandler.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in CrossPaste/crosspaste-desktop. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fe20bcad`: :bug: preserve earlier poll deadline and retry promptly on fastReconnect failure. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/src/commonMain/kotlin/com/crosspaste/sync/GeneralSyncHandler.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    private fun createCallback(
        onComplete: () -> Unit = {},
        onReconnectFailure: suspend () -> Unit = {},
    ): ResolveCallback =
            onReconnectFailure = onReconnectFailure,
        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved
        // or a user-initiated reconnect (QR scan / manual IP entry). Clear the failure
        // backoff without pushing any already-scheduled earlier poll further out, and
        // if this immediate attempt still lands in DISCONNECTED (e.g. racing the peer's
        // server coming up), fall back to the first short retry step while preserving
        // any earlier scheduled deadline.
        syncPollingManager.resetBackoffPreservingEarlierDeadline()
        emitEvent(
            SyncEvent.ForceResolve(
                currentSyncRuntimeInfo,
                createCallback(
                    onReconnectFailure = { syncPollingManager.failPreservingEarlierDeadline() },
                ),
            ),
        )
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    private fun createCallback(onComplete: () -> Unit = {}): ResolveCallback =
        // A paired-but-DISCONNECTED peer just proved reachable via mDNS serviceResolved.
        // Treat that reachability edge as a fresh start: clear the connection-failure
        // backoff so the polling fallback retries promptly if this immediate attempt
        // races the peer's server coming up, then drive an immediate reconnect.
        syncPollingManager.reset()
        forceResolve()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fe20bcad` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T18:11:21.637Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796407881637",
    "title": ":bug: preserve earlier poll deadline and retry promptly on fastReconnect failure",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "CrossPaste/crosspaste-desktop",
    "source_uri": "https://github.com/CrossPaste/crosspaste-desktop",
    "source_version": "HEAD",
    "content_hash": "b826f65e22849fa0e21cb7bb34a32e9495ad418f83d25ee94695bdb6ab4cbe70"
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
        "Harvested/verified timestamp recorded: 2026-12-04T18:11:21.637Z"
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
  "auth_token": "2958ff117145a04e768bbd6f59139180896ccd4bcf30037ccaf4e34b0e8a0935"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
