# Candidate Directive: [CD-VL4K] Environment Isolation Invariant for Host VCS Invocations

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "0f7fedaa",
  "license": "MIT",
  "timestamp": "2026-12-22T11:13:42.836Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `0f7fedaa`).  
> **License**: MIT | **Timestamp**: `2026-12-22T11:13:42.836Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant): Opposing directive on 'disable': candidate prescribes action ('always disable') while canonical Rule CANON-002 forbids it ('never disable'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an application executes local version control commands (`git`, `hg`, `svn`) to inspect untrusted or user-provided workspaces, it MUST explicitly sanitize and strip all configuration-altering, hook-enabling, and path-redirecting environment variables before spawning the process. Specifically for Git, the runner MUST strip at least: `GIT_DIR`, `GIT_WORK_TREE`, `GIT_IMPLICIT_WORK_TREE`, `GIT_COMMON_DIR`, `GIT_OBJECT_DIRECTORY`, `GIT_ALTERNATE_OBJECT_DIRECTORIES`, `GIT_INDEX_FILE`, `GIT_GRAFT_FILE`, `GIT_SHALLOW_FILE`, `GIT_PREFIX`, and `GIT_REPLACE_REF_BASE`. It MUST disable pager and lock acquisitions (`GIT_OPTIONAL_LOCKS=0`, `--no-pager`, `--no-lazy-fetch`, `--no-replace-objects`).

**WHY**:
Environment variables inherit implicitly from the parent execution context. If an application invokes `git` inside a directory or CI/CD runner where an ambient `GIT_DIR` or `GIT_WORK_TREE` points elsewhere, Git will evaluate the command against the target from the environment variable rather than the targeted directory. An attacker can set `GIT_OBJECT_DIRECTORY` or `GIT_ALTERNATE_OBJECT_DIRECTORIES` to inject arbitrary objects, spoof commit history, or cause arbitrary command execution via configured Git hooks.

**WHEN TO APPLY**:
Any tool, query engine, code analysis pipeline, or LLM agent runner executing Git commands on local or remote checkouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::Path;
use std::process::{Command, Stdio};

const REPO_ISOLATION_ENV_VARS: &[&str] = &[
    "GIT_DIR",
    "GIT_WORK_TREE",
    "GIT_IMPLICIT_WORK_TREE",
    "GIT_COMMON_DIR",
    "GIT_OBJECT_DIRECTORY",
    "GIT_ALTERNATE_OBJECT_DIRECTORIES",
    "GIT_INDEX_FILE",
    "GIT_GRAFT_FILE",
    "GIT_SHALLOW_FILE",
    "GIT_PREFIX",
    "GIT_REPLACE_REF_BASE",
];

pub fn isolated_git_cmd(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    cmd.current_dir(repo_path)
        .args([
            "--no-pager",
            "--no-lazy-fetch",
            "--no-replace-objects",
        ])
        .env("GIT_OPTIONAL_LOCKS", "0")
        .stdin(Stdio::null());

    for &var in REPO_ISOLATION_ENV_VARS {
        cmd.env_remove(var);
    }
    cmd
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inheriting process environment during Git invocation
// If caller or parent environment defines GIT_DIR=/etc/evil/git, commands
// target /etc/evil/git regardless of repo_path!
pub fn dangerous_git_cmd(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    cmd.current_dir(repo_path); // Defeated if GIT_DIR or GIT_WORK_TREE is set!
    cmd
}
```

**VERIFICATION METHOD**:
Automated integration test setting `GIT_DIR` in the test harness environment and asserting repository isolation:
```rust
#[test]
fn test_git_environment_isolation() {
    let temp_a = tempfile::tempdir().unwrap();
    let temp_b = tempfile::tempdir().unwrap();
    // Initialize git in temp_a and temp_b...
    
    std::env::set_var("GIT_DIR", temp_a.path().join(".git"));
    let mut cmd = isolated_git_cmd(temp_b.path());
    cmd.args(["rev-parse", "--git-dir"]);
    let output = cmd.output().unwrap();
    let detected_git_dir = String::from_utf8(output.stdout).unwrap();
    
    assert!(detected_git_dir.contains(temp_b.path().to_str().unwrap()));
    assert!(!detected_git_dir.contains(temp_a.path().to_str().unwrap()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:13:42.835Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant): Opposing directive on 'disable': candidate prescribes action ('always disable') while canonical Rule CANON-002 forbids it ('never disable'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0.51,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 51%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1797938022835",
    "title": "Environment Isolation Invariant for Host VCS Invocations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "1246101dfc203269cf4a8cfe90246ccbf724bf5daa51c0aa612fb4df9119f971"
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
      "status": "FAIL",
      "score": 0.4,
      "is_adversarial": false,
      "has_dangerous_security": false,
      "directive_opposition": true,
      "opposing_rule": "RULE-CANON-002 (Security and Authentication Boundary Invariant)",
      "unsupported_assumptions": [],
      "findings": [
        "DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant): Opposing directive on 'disable': candidate prescribes action ('always disable') while canonical Rule CANON-002 forbids it ('never disable')"
      ],
      "details": [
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:13:42.835Z"
      ]
    },
    "duplication_and_conflict": {
      "status": "FAIL",
      "score": 0.4,
      "is_duplicate": false,
      "duplicate_target": null,
      "is_contradiction": true,
      "conflicting_rule": "RULE-CANON-002 (Security and Authentication Boundary Invariant)",
      "findings": [
        "CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant)"
      ],
      "details": []
    }
  },
  "detected_contradictions": [
    "Canonical opposition: Clashes with RULE-CANON-002 (Security and Authentication Boundary Invariant)",
    "Conflict with RULE-CANON-002 (Security and Authentication Boundary Invariant)"
  ],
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
  "auth_token": "f12d18f80fc53a349296715e4816eeb28fc83fb808e57b258e816690a05676f4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
