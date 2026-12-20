# Candidate Directive: [CD-ESM4] cast): 兼容不支持音量调节的投放设备

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao-musicfree-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T00:41:27.163Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-maotoumao-musicfree-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao-musicfree-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T00:41:27.163Z`  
> **Learning ID**: `LEARN-EVO-maotoumao-musicfree-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `android/app/src/main/java/fun/upup/musicfree/cast/CastSession.kt`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in maotoumao/MusicFree. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `382e03f7`: cast): 兼容不支持音量调节的投放设备. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `android/app/src/main/java/fun/upup/musicfree/cast/CastSession.kt`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
    private val volume = CastVolume({ stream.gain = it }, diag::log)
    val remoteVolume: Int get() = volume.value
        device.renderingControl?.takeIf { !volume.usingStreamGain }?.let { rc ->
            soapOrNull {
            }?.let { volume.onRead(it, issued) }
    /** 调用方线程（JS / 音量键）：设远端音量，SOAP 排到 io 线程发（先记下目标值，连续按音量键时以它为基准） */
    fun setVolume(target: Int, done: (Throwable?) -> Unit) {
        val v = volume.set(target)
        // 设备不认 SetVolume：已改推流增益，不再发
        if (v == null) return done(null)
            val error = when {
                // 会话已释放：排着的请求直接结算，不发 SOAP、不让 Promise 悬着
                !alive() -> CastFailure(CastCode.NOT_READY, "session ended")
                else -> runCatching {
                }.exceptionOrNull()?.also { diag.log("SetVolume failed: $it") }
            }
            // 设备应答了（成功或明确拒绝）才核对；网络失败、会话已释放不算
            volume.sent(checkable = error == null || CastRules.isDeviceRejection(error))
            done(error)
            volume.sent(checkable = false)
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
    @Volatile var remoteVolume = -1
        private set
    /** 最近一次 setVolume 的时刻（nanoTime，0 = 没设过）：之后一小段时间里轮询读到的音量不回写 */
    @Volatile private var volumeSetAt = 0L

        device.renderingControl?.let { rc ->
            val v = soapOrNull {
            }
            // setVolume 之后一小段时间里读到的多半是旧值（请求在途或设备还没生效），不回写，免得滑条回弹、连按丢步
            val setAt = volumeSetAt
            if (v != null && (setAt == 0L || issued - setAt > VOLUME_HOLD_MS * 1_000_000)) remoteVolume = v.coerceIn(0, 100)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T00:41:27.386Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797727287386",
    "title": "cast): 兼容不支持音量调节的投放设备",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao-musicfree-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b0f239666932515e83bb58f5d21359b8ccf61c066e06306aa980d329fab7eef5"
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
        "Harvested/verified timestamp recorded: 2026-12-20T00:41:27.386Z"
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
  "auth_token": "ebf8a2ff53d520d0cec451b7733b76486ed7a161c3fba0257b0249f71bf65c11"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
