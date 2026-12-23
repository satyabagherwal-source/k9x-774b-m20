# Candidate Directive: [CD-ZNPA] Multi-Hop RPC Write-Budgeting and Graceful Drain Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "a3071040",
  "license": "MIT",
  "timestamp": "2026-12-23T08:16:35.518Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `a3071040`).  
> **License**: MIT | **Timestamp**: `2026-12-23T08:16:35.518Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
}
```

**VERIFICATION METHOD**:
Simulate delayed write streams in tokio tests:
```rust
#[tokio::test]
async fn verify_wire_budget_absorption() {
    tokio::time::pause();
    let exec_ms = 600_000; // 10 minutes
    let wire_budget = calculate_tool_reply_timeout(exec_ms);
    assert_eq!(wire_budget, Duration::from_secs(600 + 30 + 15)); // 645s
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:16:35.517Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013795517",
    "title": "Multi-Hop RPC Write-Budgeting and Graceful Drain Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "fc9220ec15d685386184532a64fc053f3ba01f516ff33ff2e3d36c4e7769b0f9"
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
        "Harvested/verified timestamp recorded: 2026-12-23T08:16:35.517Z"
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
  "auth_token": "938a1b1341576c3b07b422e505c0169e6df7789f567221f900ad94f094a67bda"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
