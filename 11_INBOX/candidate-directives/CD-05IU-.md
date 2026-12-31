# Candidate Directive: [CD-05IU] 修复收藏页和继续观看批量保存条目中途取消后缺少剧集

<!-- PROVENANCE_START
{
  "source_repository": "open-ani/animeko",
  "source_url": "https://github.com/open-ani/animeko",
  "source_version": "097f6906",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-31T16:26:13.879Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-open-ani-animeko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [open-ani/animeko](https://github.com/open-ani/animeko) (Revision: `097f6906`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-31T16:26:13.879Z`  
> **Learning ID**: `learn-github-open-ani-animeko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `app/shared/app-data/src/commonMain/kotlin/data/repository/subject/SubjectCollectionRepository.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in open-ani/animeko. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a957cbdf`: subject): 修复收藏页和继续观看批量保存条目中途取消后缺少剧集. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `app/shared/app-data/src/commonMain/kotlin/data/repository/subject/SubjectCollectionRepository.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
     * @param onFetched 当所有网络请求都成功后调用. 与保存在同一段不可取消的代码中执行, 只能做写数据库这样的短操作.
    private suspend fun fetchAndSaveSubjectCollectionsWithEpisodes(
        onFetched: suspend (items: List<AniSubjectCollection>) -> Unit = {},
        val subjectEntities = items.map { it.toEntity(lastFetched = lastFetched) }
        val episodeEntities = items
            .flatMap { it.episodes }
            .map { episode ->
                episode.toEntity1(
                    subjectId = episode.subjectId.toInt(),
                    lastFetched = lastFetched,
                )
            }
        // 开始写入后不能取消: 如果只写入了条目, 它们会被视为最新, 在缓存过期前一直没有剧集.
        // onFetched 在 REFRESH 时会先删除旧缓存 (剧集级联删除), 也要放在里面, 否则旧缓存删了新数据却没写入.
        withContext(NonCancellable) {
            onFetched(items)

            // 批量插入条目信息
            subjectCollectionDao.upsert(subjectEntities)

            // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
            episodeCollectionDao.upsert(episodeEntities)
        }
```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
     * @param onFetched 当所有网络请求都成功后调用
    private suspend inline fun fetchAndSaveSubjectCollectionsWithEpisodes(
        onFetched: (items: List<AniSubjectCollection>) -> Unit = {},
        onFetched(items)

        // 批量插入条目信息
        subjectCollectionDao.upsert(
            items.mapIndexed { index, batchSubjectCollection ->
                batchSubjectCollection.toEntity(lastFetched = lastFetched)
            },
        )
        // 必须先插入好条目信息, 否则插入 episode 会 foreign key constraint failed
        episodeCollectionDao.upsert(
            items
                .flatMap { it.episodes }
                .map { episode ->
                    episode.toEntity1(
                        subjectId = episode.subjectId.toInt(),
                        lastFetched = lastFetched,
                    )
                },
        )
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `a957cbdf` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T16:26:13.877Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798734373877",
    "title": "修复收藏页和继续观看批量保存条目中途取消后缺少剧集",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "open-ani/animeko",
    "source_uri": "https://github.com/open-ani/animeko",
    "source_version": "HEAD",
    "content_hash": "09de4854a4c3a6262b186548770c9d67bb0f78e66fab68a409f7e3b13afb5e49"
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
        "Harvested/verified timestamp recorded: 2026-12-31T16:26:13.877Z"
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
  "auth_token": "90a7bfee95bc98df79d06225d1b94439f5485aafda3dcdd921485db423baca1f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
