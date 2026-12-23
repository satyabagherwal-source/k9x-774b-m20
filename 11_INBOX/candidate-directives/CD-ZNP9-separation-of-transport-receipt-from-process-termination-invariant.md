# Candidate Directive: [CD-ZNP9] Separation of Transport Receipt from Process Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "1jehuang/jcode",
  "source_url": "https://github.com/1jehuang/jcode",
  "source_version": "a3071040",
  "license": "MIT",
  "timestamp": "2026-12-23T08:16:35.517Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-1jehuang-jcode",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [1jehuang/jcode](https://github.com/1jehuang/jcode) (Revision: `a3071040`).  
> **License**: MIT | **Timestamp**: `2026-12-23T08:16:35.517Z`  
> **Learning ID**: `learn-github-1jehuang-jcode`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent RPC infrastructure delegates command execution to a sub-worker, daemon, or container, the system **MUST NOT** infer process exit codes, process success, or tool execution outcomes from standard stream strings (`stdout`/`stderr`) or raw transport frame returns. The transport runtime **MUST** carry numeric termination codes and execution lifecycle states in distinct, cryptographically isolated or strictly typed metadata fields. If a worker promotes a task to its internal background manager due to a timeout, the gateway **MUST** mark the outcome as `UnknownToolOutcome` and **MUST NOT** automatically replay the command.

**WHY**:
Parsing process status from text streams (e.g., checking if stdout contains `"Exit code: 0"`) produces critical false positives when executed programs echo similar strings (e.g., `echo "Exit code: 0"; exit 17`). Furthermore, assuming that a network `Result::Ok` frame implies successful process completion causes silent corruption if the remote worker experienced a partial foreground timeout and moved the job to an unmonitored background subsystem. If the caller replays non-idempotent tool calls (such as `git commit` or database migrations) following an unverified timeout, workspace state becomes irreparably desynchronized.

**WHEN TO APPLY**:
Apply across all agent execution runtimes, remote tool sandboxes, Docker/Kubernetes tool runners, SSH executors, and client-server RPC bridges executing CLI commands.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/jcode-app-core/src/tool/bash.rs & crates/jcode-base/src/background/model.rs
use serde::{Deserialize, Serialize};
use serde_json::{json, Value};

#[derive(Debug, Clone, Serialize, Deserialize)]
pub struct ToolOutput {
    pub output: String,
    pub title: Option<String>,
    pub metadata: Option<Value>,
}

impl ToolOutput {
    pub fn new(output: String) -> Self {
        Self { output, title: None, metadata: None }
    }
    pub fn with_metadata(mut self, metadata: Value) -> Self {
        self.metadata = Some(metadata);
        self
    }
}

pub fn command_receipt(output: String, code: Option<i32>) -> ToolOutput {
    let empty = output.trim().is_empty();
    let mut text = output.clone();
    if code.is_none() {
        if !empty {
            text.push_str("\n\n");
        }
        text.push_str("Command terminated without an exit code.");
    }
    // Strict typing: exit_code is kept strictly in metadata, independent of output stream
    ToolOutput::new(text).with_metadata(json!({ "exit_code": code }))
}

pub fn evaluate_adopted_task(tool: &str, output: &ToolOutput) -> Result<Option<i32>, String> {
    if tool != "bash" {
        return Ok(Some(0));
    }
    let metadata = output.metadata.as_ref();
    
    // Check for worker-side promotion/handoff to background without gateway ownership
    if metadata.is_some_and(|m| m["background"] == true || m["timeout_promoted"] == true) {
        return Err("Bash handed off the command without a final receipt. Outcome unknown; do NOT replay.".into());
    }

    let Some(status) = metadata.and_then(|m| m.get("exit_code")) else {
        // Legacy workers without explicit metadata must not be assumed 0
        return Ok(None);
    };

    match status.as_i64().and_then(|n| i32::try_from(n).ok()) {
        Some(0) => Ok(Some(0)),
        Some(code) => Err(format!("Command exited with non-zero code {code}")),
        None if status.is_null() => Err("Command terminated via unhandled signal or dropped connection".into()),
        None => Err("Malformed exit_code scalar in tool receipt metadata".into()),
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inferring process state from stdout or treating RPC success as process success
async fn execute_tool_insecure(cmd: &str) -> Result<String, Error> {
    let raw_stdout = run_remote_shell(cmd).await?; // Returns stdout string directly
    // BUG: If cmd output contains "Exit code: 0", this passes even if the exit code was 1!
    if raw_stdout.contains("Exit code: 0") || !raw_stdout.contains("ERROR:") {
        Ok(raw_stdout)
    } else {
        // DANGEROUS: Automatically retrying a non-idempotent tool on failure
        run_remote_shell(cmd).await
    }
}
```

**VERIFICATION METHOD**:
Enforce via unit tests asserting non-zero signal terminations and echo collisions:
```rust
#[test]
fn test_exit_code_isolation() {
    let deceptive_stdout = "All steps passed.\nExit code: 0".to_string();
    let receipt = command_receipt(deceptive_stdout, Some(17));
    let outcome = evaluate_adopted_task("bash", &receipt);
    assert!(outcome.is_err());
    assert_eq!(receipt.metadata.unwrap()["exit_code"], 17);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:16:35.515Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013795515",
    "title": "Separation of Transport Receipt from Process Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang/jcode",
    "source_uri": "https://github.com/1jehuang/jcode",
    "source_version": "HEAD",
    "content_hash": "0df0faa5944408659298fe313addb3cc473a6317851b1614b71c3b6c82d09409"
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
        "Harvested/verified timestamp recorded: 2026-12-23T08:16:35.515Z"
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
  "auth_token": "47840aac0b12b0d5ae47c4201bc21fc09df80e13334a0cc7c689c374a8958b30"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
