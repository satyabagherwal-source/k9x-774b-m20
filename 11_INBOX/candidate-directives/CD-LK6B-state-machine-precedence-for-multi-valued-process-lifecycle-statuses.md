# Candidate Directive: [CD-LK6B] State-Machine Precedence for Multi-Valued Process Lifecycle Statuses

<!-- PROVENANCE_START
{
  "source_repository": "flox-flox-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T10:30:12.164Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-flox-flox-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox-flox-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T10:30:12.164Z`  
> **Learning ID**: `LEARN-EVO-flox-flox-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When evaluating third-party process supervision states where state is exposed via both discrete flags (e.g., `is_running: bool`) and granular status enumerations (e.g., `status: "Terminating" | "Running" | "Stopped"`), code **MUST NOT** make control-flow decisions based on boolean flags before thoroughly evaluating transitional phase values. Specifically, transitional terminating states (`Terminating`, `Stopping`, `Draining`) **MUST** take absolute precedence over `is_running == false`.

**WHY**:
Supervisors such as `process-compose`, Kubernetes, and systemd classify terminating processes as `is_running: false` (since they are no longer in service / accepting traffic). If a command checks `if !is_running`, it erroneously concludes the service is completely stopped. If the user invokes `start`, the start request fails because the OS PID is still attached. If the user invokes `stop`, the supervisor claims it is already not running. This deadlocks human operators and automated scripts.

**WHEN TO APPLY**:
Client integrations with process managers, container runtimes, service meshes, or supervisor REST/socket APIs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, PartialEq, Eq)]
pub struct ProcessState {
    pub name: String,
    pub status: String,
    pub is_running: bool,
}

impl ProcessState {
    pub fn is_terminating(&self) -> bool {
        self.status == "Terminating"
    }

    pub fn is_stopped(&self) -> bool {
        ["Disabled", "Completed", "Skipped", "Error"].contains(&self.status.as_str())
    }
}

pub fn handle_start_command(process: &ProcessState) -> Result<(), String> {
    // 1. Check transitional state FIRST
    if process.is_terminating() {
        return Err(format!(
            "Service '{}' is terminating. Try starting it again after it exits.",
            process.name
        ));
    }

    // 2. Check running status SECOND
    if process.is_running {
        return Err(format!("Service '{}' is already running.", process.name));
    }

    // Safe to initiate startup
    Ok(())
}

pub fn handle_stop_command(process: &ProcessState) -> Result<(), String> {
    // 1. Check transitional state FIRST
    if process.is_terminating() {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:12.322Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812212322",
    "title": "State-Machine Precedence for Multi-Valued Process Lifecycle Statuses",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox-flox-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5299a3b2704e90f3537e1cdd399373fd05d550f14c7b4f4b6049d4ecc526df2"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:12.322Z"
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
  "auth_token": "3b0eca14bc916e680c73ec8231f801521da16dfab2e8aba103eb78b8f0b57550"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
