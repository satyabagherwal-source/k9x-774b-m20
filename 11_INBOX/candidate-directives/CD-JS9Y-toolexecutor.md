# Candidate Directive: [CD-JS9Y] 按评审对齐 ToolExecutor 的结果读法，补停机落盘和调用权限检查

<!-- PROVENANCE_START
{
  "source_repository": "lioensky/VCPToolBox",
  "source_url": "https://github.com/lioensky/VCPToolBox",
  "source_version": "eb1b90dd",
  "license": "NOASSERTION",
  "timestamp": "2026-12-18T14:13:48.646Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lioensky-vcptoolbox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lioensky/VCPToolBox](https://github.com/lioensky/VCPToolBox) (Revision: `eb1b90dd`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-18T14:13:48.646Z`  
> **Learning ID**: `learn-github-lioensky-vcptoolbox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `Plugin/AsyncToolRunner/AsyncToolRunner.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in lioensky/VCPToolBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `87659fca`: AsyncToolRunner): 按评审对齐 ToolExecutor 的结果读法，补停机落盘和调用权限检查. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `Plugin/AsyncToolRunner/AsyncToolRunner.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
// Tasks live in this process. On shutdown or plugin reload, tasks still running are written as Failed, so
// their placeholders do not stay pending forever.
//
// The background call goes through the global PluginManager without the requesting chat's nodeToolScope:
// it reaches local tools and globally registered distributed tools, and a tool name that several connected
// nodes register may be routed to a node other than the one the chat is pinned to.
// Fields PluginManager adds when it wraps a scalar plugin output (same rule as ToolExecutor._formatResult).
const SCALAR_WRAPPER_KEYS = ['original_plugin_output', 'MaidName', 'timestamp', 'tool_call_record_id'];

/**
 * The tool's result as { failed, text }, read the way ToolExecutor reads it: undefined is a silent
 * rejection at approval, { success: false } is a business failure, a scalar output is unwrapped, and the
 * approver's note (__vcpApprovalFeedback) is kept. Text parts plus a count of images, cut at MAX_RESULT_CHARS.
 */
function readResult(result) {
    if (result === undefined) {
        return { failed: true, text: '调用在审批时被拒绝（没有留言），或没有返回结果。' };
    }
    const failed = !!(value && typeof value === 'object' && value.
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
// Tasks live in this process: a server restart ends tasks still running, and their placeholders stay pending.
/** The tool's result as text: its text parts plus a count of images, cut at MAX_RESULT_CHARS. */
function resultText(result) {
    if (!pluginManager.getPlugin?.(tool)) fail(`No tool named ${tool}.`);
    running.set(taskId, { tool: label, startedAt });
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `87659fca` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T14:13:48.644Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797603228644",
    "title": "按评审对齐 ToolExecutor 的结果读法，补停机落盘和调用权限检查",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lioensky/VCPToolBox",
    "source_uri": "https://github.com/lioensky/VCPToolBox",
    "source_version": "HEAD",
    "content_hash": "bf9cac06109244cf3d5d2539db17ddc0d11c5f92eae9fce6aa85d2242b12233c"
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
        "Harvested/verified timestamp recorded: 2026-12-18T14:13:48.644Z"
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
  "auth_token": "663bba0ff2688fc1d12da7c4fef106861e7301a1193744bb7d1e58271517c526"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
