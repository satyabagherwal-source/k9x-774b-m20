# Candidate Directive: [CD-BL24] Asymmetric Sequence Serialization Invariant for Partial-Row Merges

<!-- PROVENANCE_START
{
  "source_repository": "GreptimeTeam/greptimedb",
  "source_url": "https://github.com/GreptimeTeam/greptimedb",
  "source_version": "d737a5ad",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T08:06:51.484Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-greptimeteam-greptimedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [GreptimeTeam/greptimedb](https://github.com/GreptimeTeam/greptimedb) (Revision: `d737a5ad`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T08:06:51.484Z`  
> **Learning ID**: `learn-github-greptimeteam-greptimedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In columnar LSM-trees supporting field-level partial updates (such as `last_non_null` merge policies), concurrent write batches containing overlapping row keys MUST be serialized and inserted into the memtable strictly in monotonically increasing sequence order. Parallel execution of batch insertion MUST NOT be used for partial-merge modes.

**WHY**:
In `last_row` engines, the latest row replaces the entire key-value pair, making out-of-order memtable insertion recoverable by timestamp/sequence sort during compaction. In `last_non_null` engines, distinct columns of the same row are merged independently. If batch writes execute in parallel across multiple threads, a bulk memtable can merge earlier parts before a missing write arrives. When the intermediate merge assigns the higher sequence number to the older value, the missing write (carrying a lower sequence number) has its field permanently overwritten or hidden, resulting in silent data corruption.

**WHEN TO APPLY**:
Any time-series or columnar engine supporting partial updates, sparse cell-level patching, or Delta Lake/Hudi/Iceberg-style merges on primary key indexes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Safe Ingestion Routing Based on Merge Mode Invariant
pub async fn write_to_memtables(
    &mut self,
    region_id: RegionId,
    batch: WriteBatch,
    merge_mode: MergeMode,
) -> Result<()> {
    match merge_mode {
        // Append mode does not deduplicate; LastRow replaces entire tuple
        MergeMode::Append | MergeMode::LastRow => {
            self.write_parallel(batch).await?;
        }
        // LastNonNull merges individual attributes: MUST enforce sequence order
        MergeMode::LastNonNull => {
            for row in batch.into_sequential_iter() {
                // Must ensure each row is committed to the memtable in sequence order
                self.write_single_row_sequential(row).await?;
            }
        }
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly distributing last_non_null partial updates across worker thread pools
pub async fn write_memtables_blindly(&mut self, batch: WriteBatch) -> Result<()> {
    // CRITICAL DATA LOSS HAZARD: Batch items interleave during parallel memtable merge
    batch.into_par_iter().for_each(|row| {
        self.memtable.insert(row); // Older row can receive later sequence ID!
    });
    Ok(())
}
```

**VERIFICATION METHOD**:
Execute concurrency tests where 100 threads write disjoint columns (`col_a`, `col_b`) for the identical timestamp and primary key into a `last_non_null` table. Query the row post-compaction and assert that both `col_a` and `col_b` retain their latest non-null values without regression.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:06:51.483Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754011483",
    "title": "Asymmetric Sequence Serialization Invariant for Partial-Row Merges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "GreptimeTeam/greptimedb",
    "source_uri": "https://github.com/GreptimeTeam/greptimedb",
    "source_version": "HEAD",
    "content_hash": "80318f51e2f6e23cffb0a08597086e43f8c77254dbd39d8d1f4b424075dcb097"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:06:51.483Z"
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
  "auth_token": "9115fd2acec03746b85e91a1550722806c8a20893c03012c1d0e2a21602d545b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
