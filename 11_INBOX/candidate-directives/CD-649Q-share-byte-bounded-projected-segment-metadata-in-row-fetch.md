# Candidate Directive: [CD-649Q] share byte-bounded projected segment metadata in row fetch

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "4ab59850",
  "license": "Apache-2.0",
  "timestamp": "2026-12-11T17:49:26.174Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `4ab59850`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-11T17:49:26.174Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/query/storages/fuse/src/operations/merge_into/mutator/matched_mutator.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in databendlabs/databend. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `5d82d231`: storage): share byte-bounded projected segment metadata in row fetch. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/query/storages/fuse/src/operations/merge_into/mutator/matched_mutator.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use std::collections::BTreeMap;
use crate::io::cache::BlockMetas;
    async fn load_segment_blocks(&self, segment_idx: SegmentIndex) -> Result<BlockMetas> {
        let location = self.segment_locations.get(&segment_idx).ok_or_else(|| {
            ErrorCode::Internal(format!(
                "unexpected, segment (idx {}) not found, during applying mutation log",
                segment_idx
            ))
        })?;
        if let Some(blocks) = self.config.segment_cache.lookup_block_metas(&location.0) {
            return Ok(blocks);
        }
        let compact_segment_info = self
            .config
            .segment_cache
            .get_for_table(
                &self.config.file_owner,
                &self.config.segment_reader,
                location,
            )
            .await?;
        self.config
            .segment_cache
            .block_metas(&location.0, || compact_segment_info.block_metas())
    }

            let mut by_segment: BTreeMap<SegmentIndex, Vec<BlockIndex>> = BTreeMap::new();
            for (segment_idx, reverse_block_idx) in std::mem::take(&mut self.meta_indexes) {
                by_segment
                    .entry(segment_idx)
   
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use std::collections::hash_map::Entry;
use databend_storages_common_table_meta::meta::SegmentInfo;
        let mut segment_infos = HashMap::<SegmentIndex, SegmentInfo>::new();
        let segment_indexes = if self.target_build_optimization {
            self.meta_indexes
                .iter()
                .map(|(segment_idx, _)| *segment_idx)
                .collect::<Vec<_>>()
        } else {
            self.block_mutation_row_offset
                .keys()
                .map(|prefix| split_prefix(*prefix).0 as usize)
                .collect::<Vec<_>>()
        };

        for segment_idx in segment_indexes {
            if let Entry::Vacant(entry) = segment_infos.entry(segment_idx) {
                let location = self.segment_locations.get(&segment_idx).ok_or_else(|| {
                    ErrorCode::Internal(format!(
                        "unexpected, segment (idx {}) not found, during applying mutation log",
                        segment_idx
                    ))
                })?;
                let compact_segment_info = self
                    .config
                    .segment_cache
                    .get_for_table(
                        &self.conf
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `5d82d231` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T17:49:26.172Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797011366172",
    "title": "share byte-bounded projected segment metadata in row fetch",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "f61e65f0b5a2c9c52267f9444449d673c4c8de74bdce61a2f585eee5b054123a"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-11T17:49:26.172Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "21c116083aa0742e440414035a224bed6dd09bbfd70d96bbb5a39c0290e62d8d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
