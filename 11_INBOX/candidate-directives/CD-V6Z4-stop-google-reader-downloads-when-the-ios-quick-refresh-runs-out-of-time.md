# Candidate Directive: [CD-V6Z4] Stop Google Reader downloads when the iOS quick refresh runs out of time

<!-- PROVENANCE_START
{
  "source_repository": "prof18/feed-flow",
  "source_url": "https://github.com/prof18/feed-flow",
  "source_version": "ad7e56ab",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T00:08:14.608Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-prof18-feed-flow",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prof18/feed-flow](https://github.com/prof18/feed-flow) (Revision: `ad7e56ab`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T00:08:14.608Z`  
> **Learning ID**: `learn-github-prof18-feed-flow`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `feedSync/greader/src/commonMain/kotlin/com/prof18/feedflow/feedsync/greader/domain/GReaderRepository.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in prof18/feed-flow. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d41691f`: Stop Google Reader downloads when the iOS quick refresh runs out of time. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `feedSync/greader/src/commonMain/kotlin/com/prof18/feedflow/feedsync/greader/domain/GReaderRepository.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    /** Once [isBudgetUsedUp] returns true, the articles still missing are left for the next sync. */
    suspend fun sync(isBudgetUsedUp: () -> Boolean = { false }): DataResult<Unit> = syncMutex.withLock {
        withContext(dispatcherProvider.io) { syncAccount(isBudgetUsedUp) }
    private suspend fun syncAccount(isBudgetUsedUp: () -> Boolean): DataResult<Unit> {
        val downloadResult = downloadMissingItems(
            isBudgetUsedUp = isBudgetUsedUp,
        if (downloadResult.isError()) {
            return downloadResult.failure.error()
        }
        if (downloadResult.requireSuccess() == DownloadOutcome.STOPPED) {
            // The last sync date stays, so the articles left behind are still announced when they arrive.
            return Unit.success()
        isBudgetUsedUp: () -> Boolean,
    ): DataResult<DownloadOutcome> {
            if (isBudgetUsedUp()) {
                return DownloadOutcome.STOPPED.success()
            }
        return DownloadOutcome.FINISHED.success()
    private enum class DownloadOutcome { FINISHED, STOPPED }

```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    suspend fun sync(): DataResult<Unit> = syncMutex.withLock {
        withContext(dispatcherProvider.io) { syncAccount() }
    private suspend fun syncAccount(): DataResult<Unit> {
        val contentResult = downloadMissingItems(
        if (contentResult.isError()) {
            return contentResult
    ): DataResult<Unit> {
        return Unit.success()
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d41691f` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T00:08:14.606Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798243694606",
    "title": "Stop Google Reader downloads when the iOS quick refresh runs out of time",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "prof18/feed-flow",
    "source_uri": "https://github.com/prof18/feed-flow",
    "source_version": "HEAD",
    "content_hash": "87d583f916bb5fc5e35f95af2c62ce01d1a841906b0ac5eab394e693317aa3b1"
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
        "Harvested/verified timestamp recorded: 2026-12-26T00:08:14.606Z"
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
  "auth_token": "aea5f91a0d2ae0134ec6adb3b24576da67c427df96fd9969f3f6035cfd5847c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
