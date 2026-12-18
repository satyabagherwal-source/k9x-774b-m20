# Candidate Directive: [CD-CZLV] Distinct Environmental Resource Conflict Exit Codes in Supervised Daemons

<!-- PROVENANCE_START
{
  "source_repository": "freenet-freenet-core-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:32:35.965Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-freenet-freenet-core-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet-freenet-core-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:32:35.965Z`  
> **Learning ID**: `LEARN-EVO-freenet-freenet-core-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
A daemon process managed by an external supervisor (e.g., `systemd`, `launchd`, Windows Service Controller) MUST NOT return generic error exit codes (such as `1`) or internal instance-collision codes (such as `43` - `ALREADY_RUNNING`) when failing to bind network interfaces due to an external, unrelated process holding the port. It MUST emit a dedicated, semantically isolated exit code (e.g., `47` - `PORT_IN_USE`), and external supervisors MUST explicitly exclude this code from probation rollback triggers, post-stop self-update hooks, and aggressive process-killing routines (`pkill`).

**WHY**:
When an auto-updating daemon crashes on startup due to a transient environmental conflict (e.g., an unrelated HTTP proxy binding `0.0.0.0:7509`), reporting a generic crash code causes supervisory auto-rollback logic to classify the current version as defective. The node records a false probation crash, downloads an older release, downgrades the binary, and pins a functional version as "known bad." Furthermore, if the supervisor assumes another instance of *itself* is running (code `43`), it runs `pkill` scripts that fail to terminate the foreign process, or worse, kill unrelated user software sharing process naming substrings.

**WHEN TO APPLY**:
Apply to any daemon, service, or background agent that implements automated rollback, self-healing updates, or supervised restarts across Linux (`systemd`), macOS (`launchd`), and Windows Service Wrapper environments.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// crates/core/src/bin/commands/auto_update.rs
pub const EXIT_CODE_SUCCESS: i32 = 0;
pub const EXIT_CODE_UPDATE_NEEDED: i32 = 42;
pub const EXIT_CODE_ALREADY_RUNNING: i32 = 43;
pub const EXIT_CODE_UPDATE_TASK_ENDED: i32 = 46;
/// Port held by a non-Freenet process or companion dual-stack bind failure.
pub const EXIT_CODE_PORT_IN_USE: i32 = 47;

// Supervisor wrapper action classification
#[derive(Debug, PartialEq, Eq)]
pub enum PostStopOutcome {
    Proceed,
    PortInUse,
    ProbationCrashRecorded,
}

pub fn classify_supervisor_exit(status: i32) -> PostStopOutcome {
    match status {
        EXIT_CODE_PORT_IN_USE => {
            // Invariant: Do not hit network, do not record probation crash,
            // do not trigger downgrade rollback.
            PostStopOutcome::PortInUse
        }
        EXIT_CODE_SUCCESS | EXIT_CODE_ALREADY_RUNNING => PostStopOutcome::Proceed,
        _ => {
            // General crash: update rollback bookkeeping
            PostStopOutcome::ProbationCrashRecorded
        }
    }
}
```

```ini
# systemd unit configuration invariant
# Skips update hook on 0 (clean), 43 (already running), and 47 (port in use)
ExecStopPost=-/bin/sh -c 'case "$$SERVICE_RESULT $$EXIT_CODE" in "success killed") exit 0 ;; esac; case "$$EXIT_STATUS" in 0|43|47) ;; *) FREENET_POST_STOP_EXIT_CODE="$$EXIT_STATUS" /usr/local/bin/freenet update --quiet ;; esac'

# Exit 42 and 43 are clean exits. 47 is excluded from SuccessExitStatus so it surfaces as failed,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:32:36.161Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582756161",
    "title": "Distinct Environmental Resource Conflict Exit Codes in Supervised Daemons",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet-freenet-core-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b0fa6edd31da118b88c2b92657dfc9cd85e4f9539d661e3f787c8f6cdd22a810"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:32:36.162Z"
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
  "auth_token": "80ac6a4d2510f3be41249214f6c3196a9186d08155e1fb35d78a0540e53694d9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
