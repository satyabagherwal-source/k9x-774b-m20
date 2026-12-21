# Candidate Directive: [CD-F42Q] Guarded TOCTOU Environment Configuration Ingestion & Secret-Preserving Hashing

<!-- PROVENANCE_START
{
  "source_repository": "cachix-devenv-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-21T11:41:13.215Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-cachix-devenv-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix-devenv-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-21T11:41:13.215Z`  
> **Learning ID**: `LEARN-EVO-cachix-devenv-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing declarative key-value environment configuration (`.env` files) that influence build outputs or evaluation caching:
1. The ingestion engine MUST compute a pre-read cryptographic digest and a post-read cryptographic digest of all candidate paths. If `before_hash != after_hash`, the operation MUST abort with a transient concurrency error to prevent Time-Of-Check to Time-Of-Use (TOCTOU) corruption.
2. The caching engine MUST record file existence states (explicitly distinguishing `Missing` vs `Present { sha256 }`).
3. If environment variable substitution occurs (e.g., expanding `$HOME` or `$API_KEY`), the tracker MUST record the SHA256 digest of the secret value or merely the variable *name* and its hashed resolution—NEVER recording raw environment variable values into an observation store, logs, or cache keys.

**WHY**:
Dynamic evaluation engines like Nix or build tools assume determinism. If an editor or git checkout modifies a `.env` file midway through multi-file evaluation, variables become partially loaded across boundaries, poisoning build artifacts. Furthermore, tracking plaintext environment variables in build cache metadata risks leaking production credentials or local private tokens into shared cache databases.

**WHEN TO APPLY**:
Configuration parsers, dotenv readers, evaluation cache collectors, and Nix/Bazel primop wrappers across any programming stack.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::collections::BTreeMap;
use std::path::{Path, PathBuf};
use sha2::{Digest, Sha256};

#[derive(Clone, Debug, PartialEq, Eq)]
pub enum DotenvFileState {
    Missing,
    Present { sha256: String },
}

#[derive(Clone, Debug, PartialEq, Eq)]
pub struct DotenvFileSpec {
    pub path: PathBuf,
    pub state: DotenvFileState,
}

pub fn capture_file_states(paths: &[PathBuf]) -> Result<Vec<DotenvFileSpec>, std::io::Error> {
    paths.iter().map(|path| {
        let state = match std::fs::read(path) {
            Ok(bytes) => DotenvFileState::Present {
                sha256: hex::encode(Sha256::digest(&bytes)),
            },
            Err(e) if e.kind() == std::io::ErrorKind::NotFound => DotenvFileState::Missing,
            Err(e) => return Err(e),
        };
        Ok(DotenvFileSpec { path: path.clone(), state })
    }).collect()
}

pub fn ingest_dotenv_strictly<F>(
    paths: &[PathBuf],
    parse_and_substitute: F,
    record_env_observation: impl Fn(&str, &str), // records (var_name, value_sha256)
) -> Result<BTreeMap<String, String>, String>
where

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T11:41:13.441Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797853273441",
    "title": "Guarded TOCTOU Environment Configuration Ingestion & Secret-Preserving Hashing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cachix-devenv-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "112e3cca3f8ef8bbebfd60990852d67600caacb1ccee6df41fb47d92598fe605"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-21T11:41:13.441Z"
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
  "auth_token": "8f082a5356a8d3fb4d9937deb76619abfdeb80a5394f5a2e5afe5865d6d3ec55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
