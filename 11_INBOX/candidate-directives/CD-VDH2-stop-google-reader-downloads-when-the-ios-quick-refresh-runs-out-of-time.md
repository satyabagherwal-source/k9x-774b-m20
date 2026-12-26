# Candidate Directive: [CD-VDH2] Stop Google Reader downloads when the iOS quick refresh runs out of time

<!-- PROVENANCE_START
{
  "source_repository": "prof18-feed-flow-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T00:08:22.834Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-prof18-feed-flow-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [prof18-feed-flow-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T00:08:22.834Z`  
> **Learning ID**: `LEARN-EVO-prof18-feed-flow-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T00:08:23.028Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798243703028",
    "title": "Stop Google Reader downloads when the iOS quick refresh runs out of time",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "prof18-feed-flow-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0289500c7ec6fe294914e06627db70177c0d7513675ea5dfeef172463c991c44"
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
        "Harvested/verified timestamp recorded: 2026-12-26T00:08:23.028Z"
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
  "auth_token": "5c4cc649304601222674534c44a11ae0f5102b6bcc829b0662ac4816c5fa7785"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
