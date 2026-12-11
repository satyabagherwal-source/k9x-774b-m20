# Candidate Directive: [CD-GS0I] Android 与 iOS 播放缓存按链接分桶

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T15:37:45.299Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T15:37:45.299Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maotoumao/MusicFree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `a218b759`: Android 与 iOS 播放缓存按链接分桶. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `android/app/src/main/java/fun/upup/musicfree/audio/AudioEngine.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
     * 移除某 cacheKey 的缓存（progressive-only）：该 cacheKey 下各链接的桶（见 byteCacheKey），连同旧版只按 cacheKey 存的桶。
     * 先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
                simpleCache?.let { c ->
                    val prefix = cacheKey + BYTE_CACHE_KEY_SEPARATOR
                    HashSet(c.keys).filter { it == cacheKey || it.startsWith(prefix) }.forEach { k ->
                        try {
                            c.removeResource(k)
                        } catch (_: Exception) {
                        }
                    }
                }
                // progressive 单文件：字节缓存键在 resolver 里按 cacheKey + 解析出的链接摘要定（见 byteCacheKey）
                    .createMediaSource(placeholder.build())
                // 精确的资源按 cacheKey + 链接分桶；不精确的（音质回退 / 相似歌）绕过字节缓存
                .apply {
                    if (resolved.cacheByKey) {
                        setKey(byteCacheKey(cacheKey, resolved.url))
                    } else {
                        setCustomData(RoutingDataSource.BYPASS_CACHE)
                    }
                }
    /**
     * 字节缓存键 = cacheKey + 解析出的链接的摘要。只按 cacheKey 分桶时，插件换了链接（试听版换成完整版、换了来源）
     * 也会读到旧文件的字节：整首缓存过就一直播旧的，只缓存了一段就把新旧两个文件拼在一起。
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
     * 移除某 cacheKey 的缓存（progressive-only）。先 runOnMain 串在 configureCache 之后，再后台线程删(best-effort)；无论如何 cb 必回。
                simpleCache?.removeResource(cacheKey)
                // progressive 单文件：整首归一个稳定 cacheKey（不按易变 resolved URL），作 customCacheKey 喂 SimpleCache
                    .createMediaSource(placeholder.setCustomCacheKey(item.cacheKey).build())
                // 不精确的资源绕过字节缓存：按 cacheKey 会把不同文件拼进同一桶，按 URL 又会被同 URL 不同鉴权串用
                .apply { if (!resolved.cacheByKey) setCustomData(RoutingDataSource.BYPASS_CACHE) }
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T15:37:45.422Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797003465422",
    "title": "Android 与 iOS 播放缓存按链接分桶",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao-musicfree-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "72c0df0e37551c7feb0fa0872e1112101442764ca4ba6ede8a789e045a4f9b37"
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
        "Harvested/verified timestamp recorded: 2026-12-11T15:37:45.423Z"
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
  "auth_token": "ae400c99cd63344064284ee6c347d61357be1f3f61d6e3887fc6989bf5ffd26e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
