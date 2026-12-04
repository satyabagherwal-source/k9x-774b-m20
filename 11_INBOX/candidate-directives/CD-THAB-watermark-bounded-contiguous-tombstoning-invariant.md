# Candidate Directive: [CD-THAB] Watermark-Bounded Contiguous Tombstoning Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing MVCC garbage collection or bulk key-value cleanup in LSM-tree engines (e.g., RocksDB), you MUST NOT issue discrete point deletions (`delete(k)`) over adjacent versions of the same prefix. You MUST identify contiguous sub-ranges of stale versions and issue single transactional range deletes (`delete_range(start, end)`), where `end` is derived from an in-place big-endian byte-increment proof.

**WHY**:
Point deletions insert discrete tombstone keys into the highest LSM level (Level 0 / MemTable). During heavy update workloads, point tombstones pollute the read path, expand SST file counts, force deep binary searches, trigger tombstone compaction thrashing, and degrade read latency. Range deletions generate a single boundary range tombstone metadata marker per SST block, dropping all internal keys during compaction at zero per-key tombstone cost.

**WHEN TO APPLY**:
Apply to any database engine, LSM storage abstraction, distributed ledger, or cache indexing subsystem implementing multi-version record cleanup, document version pruning, or time-to-live (TTL) purges.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::borrow::Cow;

pub const MVCC_KEY_INLINE_SIZE: usize = 128;

#[derive(Clone, PartialEq, Eq, Debug)]
pub struct KeyBuffer {
    bytes: [u8; MVCC_KEY_INLINE_SIZE],
    len: usize,
}

impl KeyBuffer {
    pub fn copy_from(slice: &[u8]) -> Self {
        assert!(slice.len() <= MVCC_KEY_INLINE_SIZE, "Key slice exceeds inline capacity");
        let mut bytes = [0u8; MVCC_KEY_INLINE_SIZE];
        bytes[..slice.len()].copy_from_slice(slice);
        Self { bytes, len: slice.len() }
    }

    pub fn as_slice(&self) -> &[u8] {
        &self.bytes[..self.len]
    }

    pub fn increment(&mut self) -> Result<(), &'static str> {
        for byte in self.bytes[..self.len].iter_mut().rev() {
            let (val, overflow) = byte.overflowing_add(1);
            *byte = val;
            if !overflow {
                return Ok(());
            }
        }
        Err("Key overflow during boundary derivation")
    }
}

pub trait StorageBatch {
    fn delete_range(&mut self, from: &[u8], to: &[u8]);
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:57:57.825Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392677825",
    "title": "Watermark-Bounded Contiguous Tombstoning Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb-typedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f9d119932f9df91a450a8e78426532419fa97a0ad288af7a579b3e638ade76e7"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:57:57.826Z"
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
  "auth_token": "12559d770709ebaee6ded3bc8e928003ac7312fe0fe0879a37a531a3680c3863"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
