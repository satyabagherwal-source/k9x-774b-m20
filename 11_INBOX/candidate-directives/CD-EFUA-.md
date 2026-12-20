# Candidate Directive: [CD-EFUA] 兼容不支持音量调节的投放设备

<!-- PROVENANCE_START
{
  "source_repository": "maotoumao/MusicFree",
  "source_url": "https://github.com/maotoumao/MusicFree",
  "source_version": "382e03f7",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-20T00:41:10.835Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-maotoumao-musicfree",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [maotoumao/MusicFree](https://github.com/maotoumao/MusicFree) (Revision: `382e03f7`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-20T00:41:10.835Z`  
> **Learning ID**: `learn-github-maotoumao-musicfree`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    /** io 线程：设远端音量（先记下目标值，连续按音量键时以它为基准） */
    fun setVolume(volume: Int, done: (Throwable?) -> Unit) {
        val v = volume.coerceIn(0, 100)
        remoteVolume = v
        volumeSetAt = System.nanoTime()
            // 会话已释放：排着的请求直接结算，不发 SOAP、不让 Promise 悬着
            if (!alive()) return@Runnable done(CastFailure(CastCode.NOT_READY, "session ended"))
            done(
                runCatching {
                }.exceptionOrNull()?.also { diag.log("SetVolume failed: $it") },
            )

        /** setVolume 之后忽略轮询音量的时长 */
        const val VOLUME_HOLD_MS = 1500L
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `382e03f7` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T00:41:10.832Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797727270832",
    "title": "兼容不支持音量调节的投放设备",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "maotoumao/MusicFree",
    "source_uri": "https://github.com/maotoumao/MusicFree",
    "source_version": "HEAD",
    "content_hash": "baa32cab848c6cac41a3b985e7777d4270b45573241f3cf2213e5a1d36a19e7d"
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
        "Harvested/verified timestamp recorded: 2026-12-20T00:41:10.832Z"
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
  "auth_token": "bc9b9d181d096f5f01c4c9f9cbb86fb27176d06865d878343c91d9d27e18d37d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
