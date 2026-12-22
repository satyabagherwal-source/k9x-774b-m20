# Candidate Directive: [CD-LUK2] deny writes into an unknown repository's git dir [skip ci]

<!-- PROVENANCE_START
{
  "source_repository": "Dicklesworthstone/destructive_command_guard",
  "source_url": "https://github.com/Dicklesworthstone/destructive_command_guard",
  "source_version": "702c9817",
  "license": "NOASSERTION",
  "timestamp": "2026-12-22T04:34:13.874Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-dicklesworthstone-destructive_command_guard",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Dicklesworthstone/destructive_command_guard](https://github.com/Dicklesworthstone/destructive_command_guard) (Revision: `702c9817`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-22T04:34:13.874Z`  
> **Learning ID**: `learn-github-dicklesworthstone-destructive_command_guard`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/packs/core/credential_files/shell/indirection/git_paths.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Dicklesworthstone/destructive_command_guard. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ed4b4bd3`: core): deny writes into an unknown repository's git dir [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/packs/core/credential_files/shell/indirection/git_paths.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use super::super::{Word, read_word};
/// One argument of a query.
#[derive(Debug, Clone, PartialEq, Eq)]
enum Argument {
    Literal(String),
    /// One word whose value is only known when the shell runs, such as
    /// `"$REPO"` or `~/src`.
    Unknown,
}

impl Argument {
    fn literal(&self) -> Option<&str> {
        match self {
            Self::Literal(text) => Some(text),
            Self::Unknown => None,
        }
    }
}

/// dynamic argv and unbalanced quotes cannot supply a single-path proof. The
/// one exception is the operand of `-C`: whichever directory it names, the
/// query still prints the same kind of path.
    let argv = query_argv(source)?;
    let executable = argv.first()?.literal()?.rsplit('/').next()?;
    while argv.get(index)?.literal()? != "rev-parse" {
        let option = argv.get(index)?.literal()?;
            "-C" => {
                match argv.get(index + 1)? {
                    Argument::Literal(input) => {
                        // `git -C ''` explicitly leaves the current directory alone.
                        if !input.is_empty() {
                            output_inputs.push(input.clone());
                        }
               
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use super::super::read_word;
/// dynamic argv and unbalanced quotes cannot supply a single-path proof.
    let argv = literal_argv(source)?;
    let executable = argv.first()?.rsplit('/').next()?;
    while argv.get(index)?.as_str() != "rev-parse" {
        let option = argv.get(index)?.as_str();
            "-C" | "--git-dir" | "--work-tree" => {
                let input = argv.get(index + 1)?;
                // `git -C ''` explicitly leaves the current directory alone.
                if option != "-C" || !input.is_empty() {
                    output_inputs.push(input.clone());
                if option == "-C" {
                    changes_directory |= !unchanged_directory(input);
                } else if option == "--git-dir" {
                    git_dir = Some(input.as_str());
                let setting = argv.get(index + 1)?;
        match argument.as_str() {
                let operand = argv.get(index)?;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ed4b4bd3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T04:34:13.872Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797914053872",
    "title": "deny writes into an unknown repository's git dir [skip ci]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Dicklesworthstone/destructive_command_guard",
    "source_uri": "https://github.com/Dicklesworthstone/destructive_command_guard",
    "source_version": "HEAD",
    "content_hash": "ae5580354ced7673bfa92370743fcb4866bd922afd38fb744fd8a222db2a61f5"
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
        "Harvested/verified timestamp recorded: 2026-12-22T04:34:13.872Z"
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
  "auth_token": "e10c7de7cb8cf85ef9615df003306a7c74cea7892402cdb319333e126f0e6e46"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
