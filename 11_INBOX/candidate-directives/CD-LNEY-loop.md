# Candidate Directive: [CD-LNEY] loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T06:31:41.593Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T06:31:41.593Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T06:31:41.769Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797489101769",
    "title": "loop): 断点压缩存档失败后能重发，最近存档在路上时先用更早的记录",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky-vcptoolbox-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "87b7bc7959d77c551339ed793c95eff5d6a02ed58aa45acac58d4181991dcb9f"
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
        "Harvested/verified timestamp recorded: 2026-12-17T06:31:41.769Z"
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
  "auth_token": "4b44bd651b2854e3833cc39568f076bef5331ab11f2b6d052935811da797c321"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
