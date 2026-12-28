# Candidate Directive: [CD-2Y7U] External Process Subprocess Sanitization and Injection Barrier

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "cd0d10e7",
  "license": "MIT",
  "timestamp": "2026-12-28T09:37:29.274Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `cd0d10e7`).  
> **License**: MIT | **Timestamp**: `2026-12-28T09:37:29.274Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any application spawning a system VCS binary (such as `git`) from within a user-controlled, untrusted, or semi-trusted directory context MUST sanitize the environment block by explicitly stripping all domain-specific directory, path-override, and hook/graft variables, while forcing terminal non-interactivity and disabling lazy/implicit network fetching.

**WHY**:
Subprocesses like `git` respect environment variables such as `GIT_DIR`, `GIT_WORK_TREE`, and `GIT_OBJECT_DIRECTORY`. If an attacker or parent execution context defines `GIT_DIR`, a query executed against directory `/path/A` will read data from the repository defined in the environment variable instead, resulting in privilege escalation, information disclosure across tenants, or local repository poisoning. Furthermore, lazy network fetching flags (`--no-lazy-fetch`) prevent malicious commits in partial clones from triggering unauthenticated RPC calls to attacker-controlled remotes during local analytical scans.

**WHEN TO APPLY**:
Whenever wrapping Git, Mercurial, SVN, or containerized toolchains where the execution environment must be tightly bound to an explicit CLI argument path.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::Path;
use std::process::{Command, Stdio};

const FORBIDDEN_GIT_ENV: &[&str] = &[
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

pub fn create_isolated_git_command(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    cmd.current_dir(repo_path)
        .args([
            "--no-pager",
            "--no-lazy-fetch",
            "--no-replace-objects"
        ])
        .env("GIT_OPTIONAL_LOCKS", "0")
        .stdin(Stdio::null());

    for &env_var in FORBIDDEN_GIT_ENV {
        cmd.env_remove(env_var);
    }
    cmd
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Inheriting surrounding shell environment and trusting repo context
pub fn create_unsafe_git(repo_path: &Path) -> Command {
    let mut cmd = Command::new("git");
    // Vulnerable: Inherits GIT_DIR, GIT_WORK_TREE, allowing arbitrary repository hijacking
    cmd.current_dir(repo_path);
    cmd
}
```

**VERIFICATION METHOD**:
Run an integration test where `std::env::set_var("GIT_DIR", "/tmp/malicious")` is set before invoking the wrapper. Assert that the execution targets the requested repository path and that the spawned process environment does not contain `GIT_DIR`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:37:29.273Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798450649273",
    "title": "External Process Subprocess Sanitization and Injection Barrier",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "aeb820d06620625dc21250f5ac0f7e512ecb58e09636e056b64345f9cea83bcf"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:37:29.273Z"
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
  "auth_token": "083eb52cb763815c446c74b22a96a04ae3ae75bfa34f2cde4e4a6367f88844f0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
