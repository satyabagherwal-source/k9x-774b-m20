# Candidate Directive: [CD-1W5O] ssh): 槽位租约化并发加固 + 探针防重入锁修复

<!-- PROVENANCE_START
{
  "source_repository": "lioensky-vcptoolbox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T14:38:08.488Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-lioensky-vcptoolbox-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky-vcptoolbox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T14:38:08.488Z`  
> **Learning ID**: `LEARN-EVO-lioensky-vcptoolbox-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Plugin/LinuxShellExecutor/LinuxShellExecutor.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e606b631`: ssh): 槽位租约化并发加固 + 探针防重入锁修复. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/LinuxShellExecutor/LinuxShellExecutor.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
        // 在途探针集合：runId -> 探针令牌(Symbol)。
        // 用 Map 而非 Set 是为了做 owner 校验：旧探针的 finally 不得误删新探针的锁。
        this.inFlightTaskProbes = new Map();
                // 正常长命令到 syncWaitMs 时 wrapper 会主动输出 __VCP_TIMEOUT__ 正常退出，
                // 只有 SSH TCP 通道彻底僵死才会撞上 SSH_COMMAND_TIMEOUT；此时目标机 nohup
                // 进程已脱钩，断开僵死通道既不杀后台任务，又能让后续请求立刻自愈重连。
                disconnectOnCommandTimeout: true,
                signal: options.signal,
    _scheduleTaskProbeLoop(task, options = {}) {
        if (!this.inFlightTaskProbes) this.inFlightTaskProbes = new Set();
        const intervalMs = Number(options.intervalMs) > 0
            ? Number(options.intervalMs)
            : TASK_PROBE_INTERVAL_MS;
            // 防重入：远端阻塞时单次探针可能比间隔更慢，禁止叠加并发探针抢 SSH 槽位
            if (this.inFlightTaskProbes.has(task.runId)) {
                logDebug(`[LinuxShellExecutor] 探针仍在途，跳过本轮: ${task.runId}`);
                return;
            }
            // 令牌用于 owner 校验：只有持有当前令牌的探针才能在 finally 里解锁，
            // 避免被 stop 后重新 schedule 前遗留的旧探针误删新探针的锁。
            const probeToken = Symbol(task.runId);
            this.inFlightTaskProbes.set(task.runId, probeToken);
            this._probeTask(current, { silent: 
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
                disconnectOnCommandTimeout: false,
    _scheduleTaskProbeLoop(task) {
            this._probeTask(current, { silent: true }).catch((error) => {
                logDebug(`[LinuxShellExecutor] 后台任务探针失败 ${task.runId}: ${error.message}`);
            });
        }, TASK_PROBE_INTERVAL_MS);
async function handleQueryTask(executor, args = {}) {
            const probe = await executor._probeTask(task, { tailBytes: 1024 * 1024 });

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T14:38:08.650Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795963088650",
    "title": "ssh): 槽位租约化并发加固 + 探针防重入锁修复",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky-vcptoolbox-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "db100105ea6e35871406dcbcf30b3375fd3e1ee8b5e3d99def397cd957d428f5"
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
        "Harvested/verified timestamp recorded: 2026-11-29T14:38:08.651Z"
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
  "auth_token": "8983c06ce128cd7a9da8b5f4dc949bb215f1b0f62687ee98fbd4632f1155545c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
