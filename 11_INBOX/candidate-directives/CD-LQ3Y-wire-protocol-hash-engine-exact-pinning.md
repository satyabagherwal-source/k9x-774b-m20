# Candidate Directive: [CD-LQ3Y] Wire-Protocol Hash Engine Exact Pinning

<!-- PROVENANCE_START
{
  "source_repository": "freenet/freenet-core",
  "source_url": "https://github.com/freenet/freenet-core",
  "source_version": "139b2394",
  "license": "NOASSERTION",
  "timestamp": "2026-12-25T10:29:03.983Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-freenet-freenet-core",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [freenet/freenet-core](https://github.com/freenet/freenet-core) (Revision: `139b2394`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-25T10:29:03.983Z`  
> **Learning ID**: `learn-github-freenet-freenet-core`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any cryptographic or distributed system hashing data structures whose output is serialized onto the wire, used in network bloom filters, or shared across node consensus MUST pin the hashing crate to an **exact version patch** using `=x.y.z` syntax in `Cargo.toml`. Permissive semver ranges (`^` or `~`) MUST NOT be permitted.

**WHY**:
Non-cryptographic hashing libraries (e.g., `ahash`, `wyhash`, `fxhash`) make zero guarantees regarding cross-version output stability. Upgrading from `ahash 0.8.11` to `ahash 0.8.12` or minor releases can alter internal seeding algorithms, SIP rounds, or state mixing. If node $A$ constructs a visited peer set or routing bloom filter using `0.8.11` and node $B$ validates or merges it using `0.8.12`, the hashes diverge. This causes silent network partitioning, routing loops, and consensus failure.

**WHEN TO APPLY**:
- Distributed routing tables and DHTs.
- Peer-to-peer bloom filters or gossip wire structures.
- Cache keys shared across network boundaries or distributed databases.

**VERIFIED IMPLEMENTATION PATTERN**:
```toml
# Cargo.toml - Exact Semver Pinning for Wire-Consensus Invariants
[workspace.dependencies]
# Exact pin: ahash output is on the wire (`operations::visited_peers`), and
# newer 0.8.x releases hash differently, so peers would disagree. The pin also
# covers installs that do not use our lockfile. See freenet-core#6524.
ahash = "=0.8.12"
```

```rust
// crates/core/src/ring.rs - Explicitly verifying hasher compatibility
use ahash::RandomState;

#[derive(Clone)]
pub struct WireDeterministicPeerFilter {
    // Hasher initialized with static fixed keys to guarantee identical wire hashes
    state: RandomState,
}

impl WireDeterministicPeerFilter {
    pub fn new(k0: u64, k1: u64, k2: u64, k3: u64) -> Self {
        Self {
            state: RandomState::with_seeds(k0, k1, k2, k3),
        }
    }

    #[inline]
    pub fn hash_peer_id(&self, peer_bytes: &[u8]) -> u64 {
        use std::hash::{BuildHasher, Hasher};
        let mut hasher = self.state.build_hasher();
        hasher.write(peer_bytes);
        hasher.finish()
    }
}
```

**NEGATIVE CONSTRAINT**:
```toml
# ANTI-PATTERN: Floating semver permits Cargo update to alter wire hashing
[dependencies]
ahash = "0.8" # DANGER: A minor patch upgrade alters wire hash calculations
```

**VERIFICATION METHOD**:
Enforce via CI step using `cargo deny` or custom repository audit scripts:
```bash
# Check Cargo.lock and Cargo.toml for wire-critical crates
python3 -c '
import toml
c = toml.load("Cargo.toml")
dep = c["workspace"]["dependencies"]["ahash"]
assert dep.startswith("="), f"ahash must be pinned with exact =version, found: {dep}"
'
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T10:29:03.981Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798194543981",
    "title": "Wire-Protocol Hash Engine Exact Pinning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "freenet/freenet-core",
    "source_uri": "https://github.com/freenet/freenet-core",
    "source_version": "HEAD",
    "content_hash": "463095af2083fa38a7320ea1dad212893c5cb1f7f266a1e857f3fb1d2f9d3ed7"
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
        "Harvested/verified timestamp recorded: 2026-12-25T10:29:03.981Z"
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
  "auth_token": "a144ef4f66ae6ef849c5417cf05a33a6244700afd3ac204e01789ece6fc91b2b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
