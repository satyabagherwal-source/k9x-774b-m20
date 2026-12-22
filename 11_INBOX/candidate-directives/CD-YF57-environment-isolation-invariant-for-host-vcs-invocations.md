# Candidate Directive: [CD-YF57] Environment Isolation Invariant for Host VCS Invocations

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo-askgit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T11:15:54.823Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-patrickdevivo-askgit-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo-askgit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T11:15:54.823Z`  
> **Learning ID**: `LEARN-EVO-patrickdevivo-askgit-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant): Opposing directive on 'disable': candidate prescribes action ('always disable') while canonical Rule CANON-002 forbids it ('never disable'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant)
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T11:15:55.051Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; DIRECTIVE_OPPOSITION: Contradicts canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant): Opposing directive on 'disable': candidate prescribes action ('always disable') while canonical Rule CANON-002 forbids it ('never disable'); CONTRADICTORY_CLAIM: Directly opposes canonical rule RULE-CANON-002 (Security and Authentication Boundary Invariant)",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=FAIL, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=FAIL.",
  "item": {
    "id": "cand-1797938155051",
    "title": "Environment Isolation Invariant for Host VCS Invocations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo-askgit-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6d7290bfc903617a39e2cee0c50f6ac7b30aa4e2cb5ed30898e5f7c81956996a"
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
        "Harvested/verified timestamp recorded: 2026-12-22T11:15:55.051Z"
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
    "Source provenance",
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "c9f89c7fd8b1178027f2f2b540020ac1e5129457b0e65d15847ed04539665e0c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
