# Candidate Directive: [CD-X8D4] Version-Vector State Hashing for Distributed Key-Value Optimistic Concurrency

<!-- PROVENANCE_START
{
  "source_repository": "restatedev/restate",
  "source_url": "https://github.com/restatedev/restate",
  "source_version": "9599f7b2",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T08:04:40.984Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-restatedev-restate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev/restate](https://github.com/restatedev/restate) (Revision: `9599f7b2`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T08:04:40.984Z`  
> **Learning ID**: `learn-github-restatedev-restate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Any administrative or external interface modifying an aggregated state entity composed of multiple sub-keys **MUST** compute an immutable cryptographic content digest across canonical, ordered key-value bytes before rendering, and **MUST** pass this hash as a conditional CAS (Compare-And-Swap) version token upon submission.

**WHY**:
In distributed microservice and virtual object architectures, administrative clients (such as interactive CLI editors or JSON patchers) execute outside the transactional loop of the worker engine. A read-modify-write operation between fetching the state and submitting a patch can silently clobber runtime writes emitted by concurrent service executions on the same key. Computing a hash across ordered $(K, V)$ byte representations guarantees that any concurrent write invalidates the submission without requiring distributed pessimistic locks.

**WHEN TO APPLY**:
Administrative tooling, REST APIs, or background synchronization jobs interacting with keyed state backends (virtual actors, persistent workflows, NoSQL documents).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from cli/src/commands/state/util.rs & crates/types/src/state_mut.rs

use bytes::Bytes;
use sha2::{Digest, Sha256};
use std::collections::BTreeMap;

#[derive(Debug, Clone, PartialEq, Eq)]
pub struct StateMutationVersion(String);

impl StateMutationVersion {
    /// Invariant: Keys MUST be strictly ordered prior to digest computation
    /// to guarantee deterministic byte stream serialization across different runtimes.
    pub fn from_user_state(kvs: &[(Bytes, Bytes)]) -> Self {
        let mut sorted_map = BTreeMap::new();
        for (k, v) in kvs {
            sorted_map.insert(k.clone(), v.clone());
        }

        let mut hasher = Sha256::new();
        for (key, val) in sorted_map {
            // Encode length prefixes to prevent collision attacks (e.g., ["a", "bc"] vs ["ab", "c"])
            hasher.update((key.len() as u64).to_le_bytes());
            hasher.update(&key);
            hasher.update((val.len() as u64).to_le_bytes());
            hasher.update(&val);
        }

        Self(hex::encode(hasher.finalize()))
    }

    pub fn into_inner(self) -> String {
        self.0
    }
}

pub async fn execute_safe_mutation<C: StateClient>(
    client: &C,
    service: &str,
    key: &str,
    force: bool,
    mutator: impl FnOnce(&mut BTreeMap<String, Bytes>) -> Result<(), MutationError>,
) -> Result<(), MutationError> {
    let raw_state = client.fetch_state(service, key).await?;
    let kvs: Vec<(Bytes, Bytes)> = raw_state
        .iter()
        .map(|(k, v)| (Bytes::from(k.clone()), v.clone()))
        .collect();
    
    // Checkpoint the exact hash at time-of-read
    let expected_version = if force {
        None
    } else {
        Some(StateMutationVersion::from_user_state(&kvs).into_inner())
    };

    let mut working_copy = raw_state;
    mutator(&mut working_copy)?;

    // Submit mutation with CAS token
    client.patch_state(service, key, expected_version, working_copy).await?;
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Unversioned or Timestamp-Based Optimistic Locking
// Relying on timestamps or unverified payloads allows silent clobbering.
async fn unsafe_update_state(client: &Client, svc: &str, key: &str, data: HashMap<String, Bytes>) {
    // VIOLATION: Completely blind write; destroys intermediate updates
    // occurring during user prompt or network transit.
    client.post_state(svc, key, data).await.unwrap();
}
```

**VERIFICATION METHOD**:
Construct an integration test simulating two concurrent writers: Writer $A$ reads state $S_0$, pauses; Writer $B$ reads state $S_0$, applies delta $D_1$, and commits (version moves to $S_1$). Writer $A$ attempts to commit delta $D_2$ with version token $S_0$. The storage layer must reject Writer $A$ with a `PreconditionFailed` / `VersionMismatch` error code.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:04:40.983Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494680983",
    "title": "Version-Vector State Hashing for Distributed Key-Value Optimistic Concurrency",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "restatedev/restate",
    "source_uri": "https://github.com/restatedev/restate",
    "source_version": "HEAD",
    "content_hash": "a3791c207ca4127cdc2012b94a3569a72e64f187ec91b7148a706b82ecd36f58"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:04:40.983Z"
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
  "auth_token": "d5d8090abcb94e4349f74c07ee26d363a8805bcb63bf61de110a76604b7bf6f8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
