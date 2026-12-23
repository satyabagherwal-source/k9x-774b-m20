# Candidate Directive: [CD-0FAN] Multi-Hop RPC Write-Budgeting and Graceful Drain Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang-jcode-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-23T08:17:11.112Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-1jehuang-jcode-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang-jcode-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-23T08:17:11.112Z`  
> **Learning ID**: `LEARN-EVO-1jehuang-jcode-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent coordinates RPC execution across bounded network links (reverse SSH, HTTP/2 proxies, WebSockets), the coordinator's timeout for awaiting a response **MUST** be calculated as the sum of the process execution timeout, the maximum frame serialization and network transmission time for the request (`WRITE_LIMIT`), the maximum transmission time for the response (`WRITE_LIMIT`), and an explicit OS thread scheduling/drain allowance. The network wait limit **MUST NOT** equal the bare execution timeout.

$$\text{Timeout}_{\text{network}} = \text{Timeout}_{\text{exec}} + (2 \times \text{Limit}_{\text{wire}}) + \Delta_{\text{scheduling}}$$

**WHY**:
If the coordinator assigns a deadline equal to the tool's execution duration ($T_{\text{exec}}$), any large tool result payload (such as multi-megabyte git diffs or file reads) being transmitted over a high-latency link will be killed by the coordinator while the remote worker is actively writing the response frames. This creates a state desynchronization: the worker completed the mutation, but the coordinator registers a timeout, marks the worker as broken, and may abort the session or retry the call.

**WHEN TO APPLY**:
Any distributed agent runtime orchestrating tools over streams, WebSockets, gRPC, or reverse tunnels where tool execution limits are configurable by the client or LLM.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/tool/remote_exec.rs
use std::time::Duration;

pub const WRITE_LIMIT: Duration = Duration::from_secs(15);
pub const BASH_WIRE_BUDGET: Duration = WRITE_LIMIT.saturating_mul(2);
pub const SCHEDULING_ALLOWANCE: Duration = Duration::from_secs(15);

pub fn calculate_tool_reply_timeout(foreground_exec_ms: u64) -> Duration {
    Duration::from_millis(foreground_exec_ms)
        .saturating_add(BASH_WIRE_BUDGET)
        .saturating_add(SCHEDULING_ALLOWANCE)
}

pub async fn receive_call_bounded<R, T>(
    mut receiver: R,
    foreground_timeout_ms: u64,
) -> Result<T, std::io::Error> 
where
    R: FrameReceiver<Item = T>,
{
    let timeout = calculate_tool_reply_timeout(foreground_timeout_ms);
    tokio::time::timeout(timeout, receiver.recv())
        .await
        .map_err(|_| std::io::Error::new(
            std::io::ErrorKind::TimedOut,
            "Tool outcome unknown: worker reply deadline expired including wire budgets"
        ))?
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Clamping coordinator timeout exactly to the command timeout
async fn execute_with_wire_truncation<T>(cmd_timeout: Duration, stream: &mut Stream) -> Result<T> {
    // If command takes 59.9 seconds and wire write takes 0.2 seconds, this drops the response!
    tokio::time::timeout(cmd_timeout, stream.read_frame()).await?

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:17:11.278Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013831278",
    "title": "Multi-Hop RPC Write-Budgeting and Graceful Drain Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang-jcode-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2069a71a93e9a184356044b8999969696844d4cceae6dbcd545e1cc013ab49b6"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-23T08:17:11.278Z"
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
  "auth_token": "7c5d10d7fe876663cc6027e1e578d38d9d182f26a7cfce8d2b2c2929a929f736"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
