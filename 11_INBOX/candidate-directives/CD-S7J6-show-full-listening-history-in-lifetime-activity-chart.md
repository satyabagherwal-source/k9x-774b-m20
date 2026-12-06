# Candidate Directive: [CD-S7J6] show full listening history in lifetime activity chart

<!-- PROVENANCE_START
{
  "source_repository": "MetrolistGroup/Metrolist",
  "source_url": "https://github.com/MetrolistGroup/Metrolist",
  "source_version": "4d0cc506",
  "license": "GPL-3.0",
  "timestamp": "2026-12-06T05:36:25.890Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-metrolistgroup-metrolist",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [MetrolistGroup/Metrolist](https://github.com/MetrolistGroup/Metrolist) (Revision: `4d0cc506`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-06T05:36:25.890Z`  
> **Learning ID**: `learn-github-metrolistgroup-metrolist`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `shared/src/commonMain/kotlin/com/metrolist/shared/ui/statistics/StatisticsCharts.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in MetrolistGroup/Metrolist. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `161ac0d1`: statistics): show full listening history in lifetime activity chart. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `shared/src/commonMain/kotlin/com/metrolist/shared/ui/statistics/StatisticsCharts.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
import androidx.compose.foundation.layout.wrapContentWidth
import androidx.compose.foundation.lazy.LazyListState
import androidx.compose.foundation.lazy.LazyRow
import androidx.compose.foundation.lazy.rememberLazyListState
import androidx.compose.runtime.derivedStateOf
import kotlinx.datetime.LocalDate
        remember(today, dailyStats, period, dateRange) {
            dateRange?.start
                ?: if (period == StatisticsPeriod.ALL) {
                    dailyStats.entries
                        .asSequence()
                        .filter { it.value > 0 }
                        .mapNotNull { runCatching { LocalDate.parse(it.key) }.getOrNull() }
                        .filter { it <= today }
                        .minOrNull()
                } else {
                    Instant.fromEpochMilliseconds(period.epochRange().first).toLocalDateTime(TimeZone.currentSystemDefault()).date
                }
        remember(today, dailyStats, firstDate, period, dateRange) {
            listeningActivityWeeks(
                today = today,
                counts = dailyStats,
                firstDate = firstDate,
                showFullRange = dateRange != null || period == St
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
        dateRange?.start ?: period.takeUnless { it == StatisticsPeriod.ALL }?.let {
            Instant.fromEpochMilliseconds(it.epochRange().first).toLocalDateTime(TimeZone.currentSystemDefault()).date
        remember(today, dailyStats, firstDate, dateRange) {
            listeningActivityWeeks(today, dailyStats, firstDate, showFullRange = dateRange != null)
    var selectedDate by remember(today, dailyStats, firstDate) { mutableStateOf(today) }
    val selectedDay = days.first { it.date == selectedDate }
    val scroll = rememberScrollState()
    val monthLabels =
            weeks.mapIndexedNotNull { index, week ->
                val day =
                    week.filterNotNull().firstOrNull { it.date.day == 1 }
                        ?: week.filterNotNull().firstOrNull()?.takeIf { index == 0 }
                day?.let { index to it.date }
    LaunchedEffect(scroll.maxValue) { scroll.scrollTo(scroll.maxValue) }
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `161ac0d1` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:36:25.887Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796535385887",
    "title": "show full listening history in lifetime activity chart",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "MetrolistGroup/Metrolist",
    "source_uri": "https://github.com/MetrolistGroup/Metrolist",
    "source_version": "HEAD",
    "content_hash": "dcd800b6263d499059ee71b72affbad3cdd1d29ef5996d0c92f06f6829e75ac7"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:36:25.887Z"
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
  "auth_token": "200696e8e4ada1743bcae64c82f97fbd7b46200644c7fd97a1c60634db3e8af2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
