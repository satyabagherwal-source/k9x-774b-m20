# Candidate Directive: [CD-XLDB] POSIX/Fish Shell Wrapper Subshell Abort Invariant

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T08:26:16.395Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T08:26:16.395Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:26:16.558Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150376558",
    "title": "POSIX/Fish Shell Wrapper Subshell Abort Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "60f19dc8a0d1cc18f6045c8238ede3c54a9abae746e8252774f07d95d657cfdc"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:26:16.558Z"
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
  "auth_token": "325ab0dea9227e08747e5c412dd994dbb6ed6b79973593fddbb78663b215ed09"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
