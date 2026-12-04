# Candidate Directive: [CD-8L86] Atomic Local Cache Re-Hydration with Pre-Publication Validation

<!-- PROVENANCE_START
{
  "source_repository": "risingwavelabs/risingwave",
  "source_url": "https://github.com/risingwavelabs/risingwave",
  "source_version": "a3bb7bbb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-04T11:49:44.694Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-risingwavelabs-risingwave",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [risingwavelabs/risingwave](https://github.com/risingwavelabs/risingwave) (Revision: `a3bb7bbb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-04T11:49:44.694Z`  
> **Learning ID**: `learn-github-risingwavelabs-risingwave`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                    path = %metadata.key,
                    "skipping pin cache file with invalid name during recovery"
                );
                continue;
            };

            let shard_index = Self::shard_index(object_id, self.shards.len());
            let state = self.shards[shard_index].get_mut();

            // Invariant: Only publish routes that exist in the pre-registered version membership
            let Some(object) = state.objects.get_mut(&object_id) else {
                continue;
            };

            let entry = Arc::new(PinCacheFile {
                path: metadata.key,
                size: metadata.total_size as u64,
            });
            stats.objects += 1;
            stats.bytes += entry.size;
            object.published = Some(entry);
        }
        Ok(stats)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Partial publishing during iteration + destructive local cleanup on failure
pub fn new_broken(store: ObjectStoreRef, objects: Vec<u64>) -> Arc<Self> {
    let cache = Arc::new(Self::init_empty());
    // Anti-pattern 1: Launching un-tracked background task exposing unrecovered cache immediately
    tokio::spawn({
        let cache = cache.clone();
        async move {
            let mut listing = store.list("").await.unwrap();
            while let Some(file) = listing.next().await {
                // Anti-pattern 2: Deleting unknown files during scan - causes race conditions
                if !file.name.ends_with(".sst") {
                    store.delete(&file.name).await.unwrap();
                    continue;
                }
                // Anti-pattern 3: Publishing into globally shared structure before full scan validation
                let mut shard = cache.shards[0].write();
                shard.publish(file); 
            }
        }
    });
    cache // Readers immediately hit half-initialized cache
}
```

**VERIFICATION METHOD**:
Enforce verification using property and cancellation tests:
1. Intercept stream listing with an injected `Err(ObjectError::internal("injected scan error"))` and verify `PinCache::new` returns an error without publishing any entries.
2. Verify that cancelation mid-stream (`futures::poll!(&mut recovery).is_pending()`) does not delete existing files on the backing object store.
3. Validate metrics counter `pin_cache_recovery_failure_total` increments on failure, while `pin_cache_recovery_ready` remains 0.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:49:44.692Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796384984692",
    "title": "Atomic Local Cache Re-Hydration with Pre-Publication Validation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "risingwavelabs/risingwave",
    "source_uri": "https://github.com/risingwavelabs/risingwave",
    "source_version": "HEAD",
    "content_hash": "9348d6f8bdd96bcb0cdee0b613c5c4f1c9c4262a57832d303b58319eda326480"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:49:44.692Z"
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
  "auth_token": "37bc8fd31c3b127c26a3b320bcd2936c8a8b929457728a952b4d1ffe754544f6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
