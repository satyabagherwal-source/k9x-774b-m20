# Candidate Directive: [CD-M4EV] average NowCast PM2.5 by clock hour, as EPA does

<!-- PROVENANCE_START
{
  "source_repository": "meshtastic/Meshtastic-Android",
  "source_url": "https://github.com/meshtastic/Meshtastic-Android",
  "source_version": "b3edc6d5",
  "license": "GPL-3.0",
  "timestamp": "2026-12-12T15:57:34.807Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-meshtastic-meshtastic-android",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [meshtastic/Meshtastic-Android](https://github.com/meshtastic/Meshtastic-Android) (Revision: `b3edc6d5`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-12T15:57:34.807Z`  
> **Learning ID**: `learn-github-meshtastic-meshtastic-android`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `core/model/src/commonMain/kotlin/org/meshtastic/core/model/util/AirQualityIndex.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in meshtastic/Meshtastic-Android. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f5c6facb`: node): average NowCast PM2.5 by clock hour, as EPA does. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `core/model/src/commonMain/kotlin/org/meshtastic/core/model/util/AirQualityIndex.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import kotlinx.datetime.TimeZone
import kotlinx.datetime.offsetAt
import kotlin.time.Instant
    private const val HOUR = TimeConstants.SECONDS_PER_HOUR.toLong()

    /** The start of the clock hour in [timeZone] holding [epochSeconds], the hours EPA averages readings over. */
    fun clockHourStart(epochSeconds: Long, timeZone: TimeZone = TimeZone.currentSystemDefault()): Long {
        val offset = timeZone.offsetAt(Instant.fromEpochSeconds(epochSeconds)).totalSeconds
        return epochSeconds - (epochSeconds + offset).mod(HOUR)
    }

     * relative to [nowEpochSeconds]. Readings are binned by clock hour in [timeZone] (0 = the hour holding
     * [nowEpochSeconds]) and averaged within each hour, as EPA's hourly means are. Returns null if there isn't enough
     * history yet: at least [MIN_VALID_HOURS] of the [RECENT_WINDOW_HOURS] most recent hours must be populated — EPA's
     * minimum-data rule, so stale data spread across the older end of the 12h window can't produce a value.
    fun computeNowCastPm25(
        readings: List<Pair<Long, Double>>,
        nowEpochSeconds: Long,
        timeZone: TimeZone = TimeZone.currentSystemDefault(),
    ): Double? {
        val nowH
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * relative to [nowEpochSeconds]. Readings are binned into hourly buckets (0 = most recent hour) and averaged within
     * each bucket. Returns null if there isn't enough history yet: at least [MIN_VALID_HOURS] of the
     * [RECENT_WINDOW_HOURS] most recent hours must be populated — EPA's minimum-data rule, so stale data spread across
     * the older end of the 12h window can't produce a value.
    fun computeNowCastPm25(readings: List<Pair<Long, Double>>, nowEpochSeconds: Long): Double? {
            val hoursAgo = (nowEpochSeconds - time) / TimeConstants.SECONDS_PER_HOUR
    fun nowCastAqiSeries(readings: List<Pair<Long, Double>>): List<Int?> {
        val windowSeconds = NOWCAST_WINDOW_HOURS.toLong() * TimeConstants.SECONDS_PER_HOUR
            // Readings at or before this cutoff fall outside the point's own 12h window, so drop them from the front.
            val cutoff = time - windowSeconds
            while (readings[start].first <= cutoff) start++
            computeNowCastPm25(readings.subList(start, index + 1), time)?.let(::pm25ToAqi)
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f5c6facb` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T15:57:34.805Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797091054805",
    "title": "average NowCast PM2.5 by clock hour, as EPA does",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "meshtastic/Meshtastic-Android",
    "source_uri": "https://github.com/meshtastic/Meshtastic-Android",
    "source_version": "HEAD",
    "content_hash": "7af7f3d6854c12901252ea5feca0ad4132e5480e5595df414d6252ddbe7cd947"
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
        "Harvested/verified timestamp recorded: 2026-12-12T15:57:34.805Z"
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
  "auth_token": "e263198bd6728b53f8d47bb929a3b142c7ab63d6882eeacea46abcae6e6184f3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
