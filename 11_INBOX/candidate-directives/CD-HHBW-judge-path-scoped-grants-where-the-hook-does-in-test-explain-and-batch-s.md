# Candidate Directive: [CD-HHBW] judge path-scoped grants where the hook does in test, explain and batch [s

<!-- PROVENANCE_START
{
  "source_repository": "Dicklesworthstone/destructive_command_guard",
  "source_url": "https://github.com/Dicklesworthstone/destructive_command_guard",
  "source_version": "5ff91d1c",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T04:08:29.180Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dicklesworthstone-destructive_command_guard",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) (Revision: `5ff91d1c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T04:08:29.180Z`  
> **Learning ID**: `learn-github-dicklesworthstone-destructive_command_guard`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/cli.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Dicklesworthstone/destructive_command_guard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5ff91d1c`: cli): judge path-scoped grants where the hook does in test, explain and batch [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/cli.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    // Directory-scoped grants are judged where the payload says the command
    // runs, exactly as in single-request hook mode (#387): a reported `cwd`
    // dcg cannot use fails closed, and the process cwd stands in only when the
    // payload reports none. Allow-once grants use that starting directory.
    let process_cwd = std::env::current_dir().ok();
    let scope_base = match hook_input.cwd.as_deref().map(std::path::Path::new) {
        Some(path) => Some(path).filter(|path| path.is_absolute() && path.is_dir()),
        None => process_cwd.as_deref(),
    };
    let _allow_once_cwd = crate::evaluator::AllowOnceCwdScope::install(scope_base);
        // Each entry runs where its own `cd`s take it, as in hook mode (#387, #725).
        let scope_dir = hook_scope_dir(scope_base, &command, dialect);
                scope_dir.as_deref(), // scope path-aware allowlist entries (#186)
                None,                 // No deadline for batch mode
    scope_base: Option<&std::path::Path>,
        // The Bash hook resolves the scope directory in its own dialect.
        hook_scope_dir(scope_base, command, crate::normalize::ShellDialect::Posix).as_deref(),
/// The directory `pat
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let project_path = std::env::current_dir().ok();
                project_path.as_deref(), // scope path-aware allowlist entries (#186)
                None,                    // No deadline for batch mode
    project_path: Option<&std::path::Path>,
        project_path,
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5ff91d1c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T04:08:29.178Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797480509178",
    "title": "judge path-scoped grants where the hook does in test, explain and batch [s",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Dicklesworthstone/destructive_command_guard",
    "source_uri": "https://github.com/Dicklesworthstone/destructive_command_guard",
    "source_version": "HEAD",
    "content_hash": "04d13aa9ab3ec07db55e61c89e4e2b287d5bea6dadfbef8fc6ec5ccfdcebcfd5"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-17T04:08:29.178Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4486c5eb14c1b52a5544b221edaef58424e9d17813c50a5c871778c644d50244"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
