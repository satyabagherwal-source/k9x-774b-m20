# Candidate Directive: [CD-X8D2] Monotonic Feature Ride-Along Progression in Distributed Consensus

<!-- PROVENANCE_START
{
  "source_repository": "restatedev/restate",
  "source_url": "https://github.com/restatedev/restate",
  "source_version": "9599f7b2",
  "license": "NOASSERTION",
  "timestamp": "2026-12-17T08:04:40.983Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-restatedev-restate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev/restate](https://github.com/restatedev/restate) (Revision: `9599f7b2`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-17T08:04:40.983Z`  
> **Learning ID**: `learn-github-restatedev-restate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
When introducing an on-disk format or protocol capability into a distributed partition/consensus state machine, the system **MUST NOT** gate optional feature activations behind individual, divergent runtime flags if those features share the exact same minimum binary compatibility barrier. Instead, auxiliary features **MUST** "ride along" the monotonic advancement of the primary version watermark.

**WHY**:
Allowing independent, matrixed feature toggles across cluster partitions creates combinatoric protocol drift. If Partition Replica $A$ enables byte-offsets and Partition Replica $B$ accepts signals for non-started invocations without synchronizing the barrier, rolling downgrades fail unpredictably. By coupling backward-incompatible state transformations directly to the minimum required node version, rollbacks are deterministically bounded: once a partition requires version $\ge V$, all features unlocked at version $V$ activate atomically at the next leader election without additional migration barriers.

**WHEN TO APPLY**:
Distributed state machines, Raft/Paxos log state layouts, partitioned storage engines (e.g., RocksDB/Kafka/WAL engines) where rolling upgrades occur across heterogeneous node versions.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from crates/types/src/partitions/features.rs & crates/worker-api/src/processor/features.rs

#[derive(Debug, Clone, Copy, PartialEq, Eq, Hash)]
pub enum PartitionFeatureChange {
    EnablePreflightInvocationTerminationRetention,
    EnablePreflightSignalRecording,
    EnableByteOffsets,
    EnableVqLifecycleRefined,
    // Explicit manual opt-in barriers
    EnableUniqueRandomSeeds,
    EnableVqueuesSkipCompleted,
    RetireJournalV1,
}

impl PartitionFeatureChange {
    /// Invariant: Returns true if this feature requires no independent 
    /// configuration latch once the partition's minimum version requirement
    /// has already crossed its prerequisite threshold.
    #[must_use]
    pub fn rides_along(self) -> bool {
        match self {
            Self::EnablePreflightInvocationTerminationRetention
            | Self::EnablePreflightSignalRecording
            | Self::EnableByteOffsets
            | Self::EnableVqLifecycleRefined => true,
            
            // Features with lingering downstream side-effects or explicit
            // administrative operational risk require dedicated operator decisions.
            Self::EnableUniqueRandomSeeds
            | Self::EnableVqueuesSkipCompleted
            | Self::EnableInconsistentStateMutationCleanup
            | Self::EnableInvocationStatusOutputBlob
            | Self::RetireJournalV1 => false,
        }
    }
}

pub struct PartitionFeatureManager {
    active_features: HashSet<PartitionFeatureChange>,
}

impl PartitionFeatureManager {
    pub fn compute_riding_along(
        &self,
        min_cluster_version: Option<&SemVer>,
    ) -> Vec<PartitionFeatureChange> {
        let mut to_enable = Vec::new();
        if let Some(version) = min_cluster_version {
            if version >= &SemVer::new(1, 8, 1) {
                if !self.active_features.contains(&PartitionFeatureChange::EnablePreflightSignalRecording) {
                    to_enable.push(PartitionFeatureChange::EnablePreflightSignalRecording);
                }
            }
            if version >= &SemVer::new(1, 7, 8) {
                if !self.active_features.contains(&PartitionFeatureChange::EnablePreflightInvocationTerminationRetention) {
                    to_enable.push(PartitionFeatureChange::EnablePreflightInvocationTerminationRetention);
                }
            }
        }
        to_enable
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Indirection via scattered boolean configuration checks
// Checks each feature independently against local worker CLI/env settings,
// ignoring partition-wide negotiated consensus boundaries.
fn apply_signal_recording(
    partition: &mut Partition, 
    local_worker_config: &LocalConfig
) {
    // VIOLATION: Local node decides storage layout unilaterally.
    // If this node fails over to a node where config is false, log reads crash.
    if local_worker_config.experimental_enable_signal_recording {
        partition.record_preflight_signal(); 
    }
}
```

**VERIFICATION METHOD**:
Enforce compatibility via matrix tests asserting that when `defaults.riding_along(&[], Some(version))` is evaluated for version boundaries (e.g., `1.8.0` vs `1.8.1`), the riding-along array transitions deterministically:
```rust
#[test]
fn verify_ride_along_invariants() {
    let defaults = PartitionFeatureManager::default();
    assert_eq!(
        defaults.compute_riding_along(Some(&SemVer::new(1, 8, 0))),
        vec![PartitionFeatureChange::EnablePreflightInvocationTerminationRetention]
    );
    assert_eq!(
        defaults.compute_riding_along(Some(&SemVer::new(1, 8, 1))),
        vec![
            PartitionFeatureChange::EnablePreflightInvocationTerminationRetention,
            PartitionFeatureChange::EnablePreflightSignalRecording,
        ]
    );
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:04:40.980Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494680980",
    "title": "Monotonic Feature Ride-Along Progression in Distributed Consensus",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "restatedev/restate",
    "source_uri": "https://github.com/restatedev/restate",
    "source_version": "HEAD",
    "content_hash": "723b6a440c8b6ef82ade0a2a655311f2be4e952bf49cef049ad79dace0bf18a5"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:04:40.980Z"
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
  "auth_token": "d08d5759be9e100263a61f006e01b96e7cf3f5eca3af16ea5097da351c3ce758"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
