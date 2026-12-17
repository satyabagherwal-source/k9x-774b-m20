# Candidate Directive: [CD-LIEP] 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "e933a45f",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T06:31:35.281Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `e933a45f`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T06:31:35.281Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `modules/vcpLoop/breakpointCompaction.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5fb9c218`: loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `modules/vcpLoop/breakpointCompaction.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
    // 存档要写一万多 token，实测成功的中位 167 秒、最长 278 秒，300 秒总时限会把还在写的截掉。
    // 改成“多久没收到数据”判断卡住，总时限只兜底。
    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 900000, 1, 2_147_483_647);
    const idleMs = integer(env, 'LoopCompactionIdleMs', 120000, 1, 2_147_483_647);
    const maxFailures = integer(env, 'LoopCompactionMaxFailures', 2, 1, 20);
    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs, idleMs, maxFailures };
async function readCheckpointStream(body, progress = {}) {
            if (typeof delta?.content === 'string') {
                text.push(delta.content);
                progress.chars = (progress.chars ?? 0) + delta.content.length;
            }
        progress.onData?.();
// 卡住按“多久没收到数据”判断（idleMs），总时限（timeoutMs）只兜底。
// 失败时记下收到了多少字，分得清是卡住还是写得慢。按“停止”仍和这条回复一起取消。
async function sendCheckpoint(upstream, body, { timeoutMs, idleMs = timeoutMs }, fetchCheckpoint, now = Date.now) {
    const signal = upstream.signal ? AbortSignal.any([upstream.signal, timeout.signal]) : timeout.signal;
    const startedAt = now();
    const progress = { chars: 0, firstByteMs: null, stalled: false };
    let idle = null;
    const armIdle = () => {
        clearTimeout(idle
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
    const timeoutMs = integer(env, 'LoopCompactionTimeoutMs', 300000, 1, 2_147_483_647);
    const config = { mode, H, W, maxPerReply, maxOutputTokens, timeoutMs };
async function readCheckpointStream(body) {
            if (typeof delta?.content === 'string') text.push(delta.content);
async function sendCheckpoint(upstream, body, timeoutMs, fetchCheckpoint) {
    const signals = upstream.signal ? [upstream.signal, timeout.signal] : [timeout.signal];
    const signal = AbortSignal.any(signals);
            return { result: 'http_' + response.status };
        const output = await readCheckpointStream(response.body);
        return { ...output, result: checkpointResult(output) };
        return { result: upstream.signal?.aborted ? 'aborted' : timeout.signal.aborted ? 'timeout' : 'network' };
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5fb9c218` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T06:31:35.279Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797489095279",
    "title": "断点压缩存档失败后能重发，最近存档在路上时先用更早的记录",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky/VCPToolBox",
    "source_uri": "https://github.com/lioensky/VCPToolBox",
    "source_version": "HEAD",
    "content_hash": "e0bf84f59c9de19009c38e6c6385c2f52a85102377f1e3d1c3aa46bb41257ec8"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T06:31:35.279Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "11c0f9fcd882cb02218dc744fdfa39f62c61edbd9aab4b090edb395499c34e69"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
