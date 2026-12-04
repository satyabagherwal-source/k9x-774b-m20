# Candidate Directive: [CD-THAC] Checkpoint Triggering on Multi-Watermark Boundary Divergence

<!-- PROVENANCE_START
{
  "source_repository": "typedb-typedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T13:57:57.691Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-typedb-typedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb-typedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T13:57:57.691Z`  
> **Learning ID**: `LEARN-EVO-typedb-typedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:57:57.828Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392677828",
    "title": "Checkpoint Triggering on Multi-Watermark Boundary Divergence",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb-typedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8bb0689aeed0dfbf8e2b7688ae9b48bcd2723121bdd46413834eac04535afaad"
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:57:57.828Z"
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
  "auth_token": "d0c7558292a0f258a19cc3f3f3f5dd2082b082bab804f85a0eea9c1830474458"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
