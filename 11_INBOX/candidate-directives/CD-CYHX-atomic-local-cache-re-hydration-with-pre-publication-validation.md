# Candidate Directive: [CD-CYHX] Atomic Local Cache Re-Hydration with Pre-Publication Validation

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs-risingwave-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:53:08.366Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-risingwavelabs-risingwave-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs-risingwave-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:53:08.366Z`  
> **Learning ID**: `LEARN-EVO-risingwavelabs-risingwave-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing a multi-sharded local disk/memory cache that fronts remote object storage, initialization MUST be asynchronous, MUST complete a full listing scan before publishing any routes, and MUST fail atomically without exposing partially recovered shard states. The system MUST yield the async runtime budget (`consume_budget()`) during unbounded metadata scanning and MUST discard invalid or unverified file routes in memory while leaving physical assets untouched for asynchronous garbage reclamation.

**WHY**:
Exposing an incompletely recovered cache allows concurrent reader threads to register false cache misses, resulting in high-latency remote fallbacks, cache stampedes against object storage, or reads of corrupt temporary files left behind by ungraceful node restarts. Deleting malformed or unverified files during recovery introduces catastrophic race conditions with background down-loaders or concurrent storage instances sharing local volume mounts.

**WHEN TO APPLY**:
Apply to any tiered storage system, local block cache, SSTable local pinning mechanism, or high-throughput embedded key-value engine (RocksDB, SlateDB, Hummock) re-hydrating indices from local disks or persistent block volumes on startup.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// File: src/storage/src/hummock/pin_cache/recovery.rs
use std::sync::Arc;
use futures::TryStreamExt;
use risingwave_hummock_sdk::HummockSstableObjectId;
use risingwave_object_store::object::{ObjectMetadataIter, ObjectResult};

pub(super) struct RecoveryStats {
    pub objects: u64,
    pub bytes: u64,
}

impl PinCache {
    /// Validates and parses object IDs from physical file paths.
    /// Rejects non-canonical representations (leading zeros, explicit signs, non-numeric suffixes).
    pub(super) fn parse_object_id(path: &str) -> Option<HummockSstableObjectId> {
        let stem = path.strip_suffix(".sst")?;
        if stem.starts_with('+') || (stem.len() > 1 && stem.starts_with('0')) {
            return None;
        }
        stem.parse::<u64>().ok().map(Into::into)
    }

    /// Recovers local files selected by the initial pin-policy/version membership before sharing.
    /// The cache remains private until the complete inventory succeeds.
    pub(super) async fn recover_local_files(
        &mut self,
        mut objects: ObjectMetadataIter,
    ) -> ObjectResult<RecoveryStats> {
        let mut stats = RecoveryStats::default();
        while let Some(metadata) = objects.try_next().await? {
            // Prevent cooperative task starvation during large local listings
            tokio::task::consume_budget().await;

            if metadata.key.is_empty() || metadata.key.ends_with('/') {
                continue;
            }
            let Some(object_id) = Self::parse_object_id(&metadata.key) else {
                tracing::warn!(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:53:08.513Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796385188513",
    "title": "Atomic Local Cache Re-Hydration with Pre-Publication Validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs-risingwave-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "23fd388db07ec77c5e19fcf792327b1a74f40c39d7c62754e149672a56c8dc30"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:53:08.514Z"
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
  "auth_token": "916582fec75ac3985ccad05bfef5cfdfe4c8ee39e104dcb50448ea293527aa87"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
