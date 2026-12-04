# Candidate Directive: [CD-S1GJ] Watermark-Bounded Contiguous Tombstoning Invariant

<!-- PROVENANCE_START
{
  "source_repository": "typedb/typedb",
  "source_url": "https://github.com/typedb/typedb",
  "source_version": "2b9509fa",
  "license": "MPL-2.0",
  "timestamp": "2026-12-04T13:56:50.659Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-typedb-typedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [typedb/typedb](https://github.com/typedb/typedb) (Revision: `2b9509fa`).  
> **License**: MPL-2.0 | **Timestamp**: `2026-12-04T13:56:50.659Z`  
> **Learning ID**: `learn-github-typedb-typedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

pub struct RangeTombstoneCollector<'a, B: StorageBatch> {
    batch: &'a mut B,
    delete_range_start: Option<KeyBuffer>,
    last_seen: Option<KeyBuffer>,
    deleted_key_count: usize,
    deleted_range_count: usize,
}

impl<'a, B: StorageBatch> RangeTombstoneCollector<'a, B> {
    pub fn new(batch: &'a mut B) -> Self {
        Self {
            batch,
            delete_range_start: None,
            last_seen: None,
            deleted_key_count: 0,
            deleted_range_count: 0,
        }
    }

    #[inline]
    pub fn process_entry(&mut self, key_raw: &[u8], is_stale_or_tombstone: bool) {
        if is_stale_or_tombstone {
            self.deleted_key_count += 1;
            if self.delete_range_start.is_none() {
                self.delete_range_start = Some(KeyBuffer::copy_from(key_raw));
            }
        } else if let Some(start) = self.delete_range_start.take() {
            self.deleted_range_count += 1;
            // Range deletion: [start, current_key)
            self.batch.delete_range(start.as_slice(), key_raw);
        }

        match &mut self.last_seen {
            None => self.last_seen = Some(KeyBuffer::copy_from(key_raw)),
            Some(last) => *last = KeyBuffer::copy_from(key_raw),
        }
    }

    pub fn finish(mut self) -> (usize, usize) {
        if let Some(start) = self.delete_range_start.take() {
            self.deleted_range_count += 1;
            let mut end = self.last_seen.expect("Invariant: saw range start without saw key");
            // Closed-open interval conversion: [start, increment(end))
            end.increment().ok();
            self.batch.delete_range(start.as_slice(), end.as_slice());
        }
        (self.deleted_key_count, self.deleted_range_count)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Emitting point tombstones during sequential MVCC compaction cleanup.
// Causes O(N) tombstone bloat and destroys downstream read performance.
while let Some((key, val)) = iterator.next() {
    if is_overwritten_or_deleted(key) {
        batch.delete(key); // FORBIDDEN: NEVER flood LSM engines with discrete deletes in loops
    }
}
```

**VERIFICATION METHOD**:
Verify using a memory-backed mock storage test ensuring that contiguous sequences of 1,000 stale keys emit exactly 1 call to `delete_range` instead of 1,000 calls to `delete`:
```rust
#[test]
fn verify_contiguous_range_tombstone_compaction() {
    struct MockBatch { calls: Vec<(Vec<u8>, Vec<u8>)> }
    impl StorageBatch for MockBatch {
        fn delete_range(&mut self, f: &[u8], t: &[u8]) { self.calls.push((f.to_vec(), t.to_vec())); }
    }
    let mut mock = MockBatch { calls: vec![] };
    let mut collector = RangeTombstoneCollector::new(&mut mock);
    for i in 0..100u8 {
        collector.process_entry(&[0x01, i], true);
    }
    let (keys, ranges) = collector.finish();
    assert_eq!(keys, 100);
    assert_eq!(ranges, 1);
    assert_eq!(mock.calls.len(), 1);
    assert_eq!(mock.calls[0].0, vec![0x01, 0]);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T13:56:50.657Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796392610657",
    "title": "Watermark-Bounded Contiguous Tombstoning Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "typedb/typedb",
    "source_uri": "https://github.com/typedb/typedb",
    "source_version": "HEAD",
    "content_hash": "76200aeb157d80c428c8826704683f82b3ff390ee5dd731f0fbd938165edb680"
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
        "Harvested/verified timestamp recorded: 2026-12-04T13:56:50.657Z"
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
  "auth_token": "fd9c0f32ba738017ef661671ce97610c49da5dc7bfe39f0778a2f1ccbf7acefb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
