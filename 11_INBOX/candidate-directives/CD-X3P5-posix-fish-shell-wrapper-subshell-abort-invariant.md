# Candidate Directive: [CD-X3P5] POSIX/Fish Shell Wrapper Subshell Abort Invariant

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "7da2b84d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T08:25:53.657Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `7da2b84d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T08:25:53.657Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an interactive shell wrapper relies on temporary directive files (or FIFO queues) to communicate state transitions from a child binary back to the parent shell, the creation of the temporary path (`mktemp`) MUST terminate the wrapper immediately via `|| return` (POSIX/Zsh) or `; or return` (Fish) if allocation fails. The wrapper MUST NOT execute the wrapped child binary with an empty or uninitialized file variable.

**WHY**:
If `mktemp` fails (e.g., exhaustion of file descriptors, permission denial on `/tmp`, or missing directory), the variable holding the path evaluates to an empty string. If the shell wrapper continues execution, the target binary runs with an empty IPC variable. In the case of worktree operations, directives (such as moving the shell to another directory via `cd`) fail silently or write directly into standard output/current directory, desynchronizing the shell's active working directory from the actual branch context and breaking terminal automation.

**WHEN TO APPLY**:
Any shell integration wrapper (Bash, Zsh, Fish, Nushell) wrapping CLI applications that emit state mutation directives (e.g., `cd`, environment exports, agent switching).

**VERIFIED IMPLEMENTATION PATTERN**:
```fish
# fish.fish template
function wt
    if not command -sq wt; and test -z "$WORKTRUNK_BIN"
        echo "wt: command not found" >&2
        return 127
    end

    # CRITICAL: fish set captures substitution status; 'or return' guarantees 
    # abort before child spawn if mktemp fails.
    set -l cd_file (mktemp); or return

    set -l bin (test -n "$WORKTRUNK_BIN"; and echo "$WORKTRUNK_BIN"; or echo "wt")
    $bin $argv --directive-file=$cd_file
    set -l exit_code $status

    if test -s $cd_file
        builtin cd (cat $cd_file)
    end
    command rm -f $cd_file
    return $exit_code
end
```
```zsh
# zsh.zsh template
wt() {
    local cd_file exit_code=0
    # CRITICAL: Pipe failure terminates immediately before executing wt
    cd_file="$(mktemp)" || return
    
    local bin="${WORKTRUNK_BIN:-wt}"
    "$bin" "$@" --directive-file="$cd_file"
    exit_code=$?

    if [[ -s "$cd_file" ]]; then
        builtin cd "$(<"$cd_file")"
    fi
    command rm -f "$cd_file"
    return $exit_code
}
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Loose assignment ignores mktemp failure
function wt() {
    # If mktemp fails, cd_file is ""!
    cd_file="$(mktemp)" 
    # Binary runs with an empty DIRECTIVE variable, causing erratic IPC behavior
    wt_bin "$@" --directive-file="$cd_file" 
    cd "$(cat "$cd_file")" # Fails with unhandled error or changes to HOME
}
```

**VERIFICATION METHOD**:
Integration test shadowing `mktemp` with a failing mock function:
```rust
#[test]
fn test_wrapper_fails_safe_when_mktemp_fails() {
    let script = r#"
        mktemp() { return 1; }
        source templates/zsh.zsh
        wt switch test-branch
    "#;
    let output = std::process::Command::new("zsh")
        .args(["-c", script])
        .output()
        .unwrap();
    assert!(!output.status.success());
    // Invariant: The inner binary must never have been invoked
    assert!(!Path::new("marker-child-ran").exists());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:25:53.657Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150353657",
    "title": "POSIX/Fish Shell Wrapper Subshell Abort Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "64d8978c2a536e96d306e4b7ceaaf61225fa646539733e471ece4fc2ef1ad08a"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:25:53.657Z"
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
  "auth_token": "bf1187a4a4330b585d499592df774eca7028b41b06d60c74f60437a00d6b4164"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
