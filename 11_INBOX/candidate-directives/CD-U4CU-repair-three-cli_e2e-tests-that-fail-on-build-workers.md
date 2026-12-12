# Candidate Directive: [CD-U4CU] Repair three cli_e2e tests that fail on build workers

<!-- PROVENANCE_START
{
  "source_repository": "Dicklesworthstone/destructive_command_guard",
  "source_url": "https://github.com/Dicklesworthstone/destructive_command_guard",
  "source_version": "4d962a93",
  "license": "NOASSERTION",
  "timestamp": "2026-12-12T05:47:56.431Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dicklesworthstone-destructive_command_guard",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) (Revision: `4d962a93`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-12T05:47:56.431Z`  
> **Learning ID**: `learn-github-dicklesworthstone-destructive_command_guard`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tests/cli_e2e.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Dicklesworthstone/destructive_command_guard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ceb2470a`: Repair three cli_e2e tests that fail on build workers. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `tests/cli_e2e.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The path dcg records for itself when it installs a hook. Linux reports a
/// running executable with symlinks resolved, so a checkout reached through a
/// linked directory is recorded by its real path.
fn recorded_dcg_path() -> String {
    let binary = dcg_binary();
    let recorded = if cfg!(target_os = "linux") {
        binary.canonicalize().expect("resolve the test binary")
    } else {
        binary
    };
    recorded.to_string_lossy().into_owned()
}

/// Run a `dcg` subcommand with an isolated HOME/XDG on a terminal where the
/// operator confirms any approval dialog, and capture output.
fn run_dcg_subcmd_confirmed(args: &[&str]) -> std::process::Output {
    let mut command = Command::new(dcg_binary());
    command
        .args(args);
    approval_terminal::run(&command, "y")
    let bad = run_dcg_subcmd_confirmed(&["allow", "--reason", "test", "core:reset-hard"]);
    let bad_stderr = String::from_utf8_lossy(&bad.stderr);
        !bad.status.success() && bad_stderr.contains("Unknown pack ID 'core'"),
        "`dcg allow core:reset-hard` must be rejected (group prefix never matches).\nstderr: {bad_stderr}"
    let good = run_dcg_subcmd_confirmed(&["allow", "--reason
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// Run a `dcg` subcommand with an isolated HOME/XDG and capture output.
fn run_dcg_subcmd(args: &[&str]) -> std::process::Output {
    Command::new(dcg_binary())
        .args(args)
        .output()
        .expect("failed to run dcg subcommand")
    let bad = run_dcg_subcmd(&["allow", "--reason", "test", "core:reset-hard"]);
        !bad.status.success(),
        "`dcg allow core:reset-hard` must be rejected (group prefix never matches)"
    let good = run_dcg_subcmd(&["allow", "--reason", "ok", "core.git:reset-hard"]);
        let expected_dcg = dcg_binary().to_string_lossy().into_owned();
            command.contains(binary.to_string_lossy().as_ref()),
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ceb2470a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T05:47:56.429Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797054476429",
    "title": "Repair three cli_e2e tests that fail on build workers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Dicklesworthstone/destructive_command_guard",
    "source_uri": "https://github.com/Dicklesworthstone/destructive_command_guard",
    "source_version": "HEAD",
    "content_hash": "9d2bed22fe6a6a1fd6802319a1d756af20071911dab4ca7d3ebe6b8bb6903944"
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
        "Harvested/verified timestamp recorded: 2026-12-12T05:47:56.429Z"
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
  "auth_token": "35e08e6737f69f87e421650cdf5be721ba366c865a1f58b297390c9fd9ea4bbd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
