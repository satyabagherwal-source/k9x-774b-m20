# Candidate Directive: [CD-0PSB] Monotonic Feature Ride-Along Progression in Distributed Consensus

<!-- PROVENANCE_START
{
  "source_repository": "restatedev-restate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:07:23.326Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-restatedev-restate-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [restatedev-restate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:07:23.326Z`  
> **Learning ID**: `LEARN-EVO-restatedev-restate-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:07:23.527Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494843527",
    "title": "Monotonic Feature Ride-Along Progression in Distributed Consensus",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "restatedev-restate-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e6f0d067430dd78a1383a0b0b28791b4314c61ac3816b8ade06f23652ee9f43b"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:07:23.527Z"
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
  "auth_token": "1d0610f17844c9509c701437a3083e86290a4fe6eb512dc0cbae112f34b7dda6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
