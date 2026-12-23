# Candidate Directive: [CD-0FAM] Separation of Transport Receipt from Process Termination Invariant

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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-23T08:17:11.275Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798013831275",
    "title": "Separation of Transport Receipt from Process Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "1jehuang-jcode-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5380853e66cbf72772fee94b6719d0df388871cf1d691ed4aecc7acea242e831"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-23T08:17:11.276Z"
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
  "auth_token": "b4471eb1dd8f7f633b17f0984bc5c71e3b5866adea7f1413f6b3c7a4165188fd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
