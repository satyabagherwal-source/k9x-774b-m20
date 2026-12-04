# Candidate Directive: [CD-S1GK] Checkpoint Triggering on Multi-Watermark Boundary Divergence

<!-- PROVENANCE_START
{
  "source_repository": "typedb/typedb",
  "source_url": "https://github.com/typedb/typedb",
  "source_version": "2b9509fa",
  "license": "MPL-2.0",
  "timestamp": "2026-12-04T13:56:50.660Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-typedb-typedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb/typedb](https://github.com/typedb/typedb) (Revision: `2b9509fa`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-04T13:56:50.660Z`  
> **Learning ID**: `learn-github-typedb-typedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Storage engines tracking multi-version states with asynchronous background compaction MUST NOT trigger checkpoints based solely on write log sequence increments (`watermark > prev_checkpoint`). The checkpoint determination function MUST evaluate both the write watermark AND the compaction/cleanup progress sequence watermark (`earliest_uncleaned`).

**WHY**:
In workloads dominated by point/range deletes or bulk data migrations followed by periods of low or zero write traffic, relying only on write watermarks means the checkpoint manager will never trigger. Consequently, compacted SST states, dropped version records, and metadata increments remain un-checkpointed on disk. A restart forces the database to reconstruct state using obsolete metadata, triggering redundant compaction iterations or reading stale metadata files.

**WHEN TO APPLY**:
Storage layer engines, MVCC engines, LSM architectures, or snapshot managers where background cleanup progress alters persistent metadata independent of write requests.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct StorageMetadata {
    pub watermark: u64,
    pub cleanup_sequence_number: Option<u64>,
}

impl StorageMetadata {
    pub fn new(watermark: u64, cleanup_seq: u64) -> Self {
        Self { watermark, cleanup_sequence_number: Some(cleanup_seq) }
    }
}

pub struct CheckpointController {
    db_name: String,
    last_checkpoint: StorageMetadata,
}

impl CheckpointController {
    pub fn new(db_name: String, initial: StorageMetadata) -> Self {
        Self { db_name, last_checkpoint: initial }
    }

    pub fn evaluate_and_checkpoint<F>(&mut self, current_watermark: u64, current_earliest_uncleaned: u64, mut do_checkpoint: F) -> bool 
    where
        F: FnMut(&str, StorageMetadata) -> Result<(), &'static str>,
    {
        let prev_cleanup = self.last_checkpoint.cleanup_sequence_number.unwrap_or(0);
        let write_advanced = self.last_checkpoint.watermark < current_watermark;
        let cleanup_advanced = prev_cleanup < current_earliest_uncleaned;

        if write_advanced || cleanup_advanced {
            let next_meta = StorageMetadata::new(current_watermark, current_earliest_uncleaned);
            if do_checkpoint(&self.db_name, next_meta).is_ok() {
                self.last_checkpoint = next_meta;
                return true;
            }
        }
        false
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Only checking the write log sequence number.
// When an idle database finishes cleaning millions of records, this condition fails
// to trigger, completely leaving post-cleanup states un-checkpointed.
if prev_checkpoint_watermark < current_watermark {
    checkpoint_storage(); // BUG: Fails to preserve compacted state under low write rates!
}
```

**VERIFICATION METHOD**:
Simulate zero write operations (`current_watermark == last_checkpoint.watermark`), advance `earliest_uncleaned`, and verify via unit test that `evaluate_and_checkpoint` returns `true` and commits new metadata.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:56:50.660Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392610660",
    "title": "Checkpoint Triggering on Multi-Watermark Boundary Divergence",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb/typedb",
    "source_uri": "https://github.com/typedb/typedb",
    "source_version": "HEAD",
    "content_hash": "381f4341fd29d2c85f6a9ed9aba4fd36b2e60801c230d3aab1d67b9dcc5fd704"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:56:50.660Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "876972e7c0a4d42e7aced7e104a5e935b5c7123dac6bb45e057ff058218626dc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
