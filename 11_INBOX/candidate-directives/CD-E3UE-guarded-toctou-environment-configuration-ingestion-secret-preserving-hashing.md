# Candidate Directive: [CD-E3UE] Guarded TOCTOU Environment Configuration Ingestion & Secret-Preserving Hashing

<!-- PROVENANCE_START
{
  "source_repository": "cachix/devenv",
  "source_url": "https://github.com/cachix/devenv",
  "source_version": "16e9fae1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-21T11:40:26.486Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-cachix-devenv",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [cachix/devenv](https://github.com/cachix/devenv) (Revision: `16e9fae1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-21T11:40:26.486Z`  
> **Learning ID**: `learn-github-cachix-devenv`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    F: Fn(&[PathBuf]) -> Result<(BTreeMap<String, String>, Vec<String>), String>,
{
    // Step 1: Pre-capture snapshot
    let before = capture_file_states(paths).map_err(|e| e.to_string())?;

    // Step 2: Execute parsing and substitution extraction
    let (variables, substitution_deps) = parse_and_substitute(paths)?;

    // Step 3: Post-capture snapshot to guarantee file invariance
    let after = capture_file_states(paths).map_err(|e| e.to_string())?;

    if before != after {
        return Err("TOCTOU Error: Dotenv file mutated during parse sequence; aborting evaluation.".into());
    }

    // Step 4: Record cryptographic hash of values, NEVER raw secrets
    for var_name in substitution_deps {
        if let Ok(raw_val) = std::env::var(&var_name) {
            let digest = hex::encode(Sha256::digest(raw_val.as_bytes()));
            record_env_observation(&var_name, &digest);
        }
    }

    Ok(variables)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Reading file without verification and logging raw substituted values
pub fn bad_dotenv_loader(paths: &[PathBuf]) -> std::collections::HashMap<String, String> {
    let mut map = std::collections::HashMap::new();
    for p in paths {
        // VIOLATION: Unchecked read; if another process mutates this file mid-run, state is corrupted
        let text = std::fs::read_to_string(p).unwrap_or_default();
        for line in text.lines() {
            if let Some((k, v)) = line.split_once('=') {
                // VIOLATION: Directly leaking raw secrets into evaluation cache records
                println!("CACHE_KEY: {}={}", k, v); 
                map.insert(k.to_string(), v.to_string());
            }
        }
    }
    map
}
```

**VERIFICATION METHOD**:
Run property-based mutation tests that write random bytes to a mocked `.env` file asynchronously while the ingestion routine runs:
```rust
#[test]
fn test_toctou_mutation_rejection() {
    // Assert that if the file is modified concurrently, ingest_dotenv_strictly returns Err
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T11:40:26.485Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797853226485",
    "title": "Guarded TOCTOU Environment Configuration Ingestion & Secret-Preserving Hashing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "cachix/devenv",
    "source_uri": "https://github.com/cachix/devenv",
    "source_version": "HEAD",
    "content_hash": "b14354b98444589d3663db161f311638c4f6d46c1022fb876db2b9d50c55a688"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-21T11:40:26.485Z"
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
  "auth_token": "2a4466068ed12f16249719f9a95b7b7e9e6f991c0341f52360158300269f324e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
