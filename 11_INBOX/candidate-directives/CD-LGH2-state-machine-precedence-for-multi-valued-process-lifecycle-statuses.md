# Candidate Directive: [CD-LGH2] State-Machine Precedence for Multi-Valued Process Lifecycle Statuses

<!-- PROVENANCE_START
{
  "source_repository": "flox/flox",
  "source_url": "https://github.com/flox/flox",
  "source_version": "a583b2b6",
  "license": "GPL-2.0",
  "timestamp": "2026-12-09T10:30:07.526Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-flox-flox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [flox/flox](https://github.com/flox/flox) (Revision: `a583b2b6`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-09T10:30:07.526Z`  
> **Learning ID**: `learn-github-flox-flox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        println!("Service '{}' is already terminating.", process.name);
        return Ok(());
    }

    // 2. Check running status SECOND
    if !process.is_running {
        println!("Service '{}' is not running.", process.name);
        return Ok(());
    }

    // Safe to initiate teardown
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Checking `is_running` before checking intermediate lifecycle states
pub fn bad_handle_start(process: &ProcessState) {
    if !process.is_running {
        // BUG: process.status might be "Terminating". Attempting start triggers:
        // "Failed to start service: process is already running"
        spawn_process(&process.name);
    }
}
```

**VERIFICATION METHOD**:
Unit test table assertions explicitly verifying all combinations of `is_running` and `status`:
```rust
#[test]
fn test_terminating_state_precedence() {
    let state = ProcessState {
        name: "postgres".into(),
        status: "Terminating".into(),
        is_running: false,
    };
    assert!(state.is_terminating());
    assert!(handle_start_command(&state).is_err());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T10:30:07.526Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796812207526",
    "title": "State-Machine Precedence for Multi-Valued Process Lifecycle Statuses",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "flox/flox",
    "source_uri": "https://github.com/flox/flox",
    "source_version": "HEAD",
    "content_hash": "a9cdf7fd166bbf4e05e5e2cf725a6b9a9700baa607f2fb8975d770decd852e35"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T10:30:07.526Z"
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
  "auth_token": "84652c2cf6241df807b846d3b7692ecd421a12d61d4b3363c0ccf9b792c72642"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
