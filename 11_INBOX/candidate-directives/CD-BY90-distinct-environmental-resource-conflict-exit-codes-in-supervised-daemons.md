# Candidate Directive: [CD-BY90] Distinct Environmental Resource Conflict Exit Codes in Supervised Daemons

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "65a99e54",
  "license": "NOASSERTION",
  "timestamp": "2026-12-18T08:31:47.748Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `65a99e54`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-18T08:31:47.748Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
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
# but left out of RestartPreventExitStatus to allow bounded transient retries.
SuccessExitStatus=42 43
RestartPreventExitStatus=43
StartLimitBurst=5
StartLimitIntervalSec=120
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Folding host port conflicts into generic crash or already-running exits
fn handle_bind_error(err: std::io::Error) -> ! {
    if err.kind() == std::io::ErrorKind::AddrInUse {
        // HAZARD: Supervisor executes `pkill -f freenet` and kills unrelated services,
        // or executes `freenet rollback` degrading a perfectly sound binary.
        std::process::exit(1); // or std::process::exit(43);
    }
    std::process::exit(1);
}
```

**VERIFICATION METHOD**:
Run an integration test where a dummy TCP listener binds the daemon's configured port (`127.0.0.1:7509`). Spawn the daemon binary under an automated supervisor harness:
1. Assert the daemon exits strictly with exit code `47`.
2. Assert the supervisor does *not* invoke the downgrade updater binary.
3. Assert the probation failure counter in local state remains incremented by `0`.
4. Assert no `SIGKILL` or `pkill` is dispatched to the system process table.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:47.746Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582707746",
    "title": "Distinct Environmental Resource Conflict Exit Codes in Supervised Daemons",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "dbe6152e4705cbf3855ee711ab134e8629e8db7b5afe15ea6c5c6e495a73e32f"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
      "status": "WARN",
      "score": 0.5,
      "is_generic_pattern": false,
      "has_local_paths": true,
      "findings": [
        "LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:47.746Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "98081115172998b995754b154cf3398d9a30927629bdbf49a916dc3ded066fd7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
