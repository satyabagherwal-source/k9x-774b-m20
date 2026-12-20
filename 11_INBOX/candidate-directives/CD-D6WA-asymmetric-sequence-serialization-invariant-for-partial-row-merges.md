# Candidate Directive: [CD-D6WA] Asymmetric Sequence Serialization Invariant for Partial-Row Merges

<!-- PROVENANCE_START
{
  "source_repository": "greptimeteam-greptimedb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:08:06.227Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-greptimeteam-greptimedb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [greptimeteam-greptimedb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:08:06.227Z`  
> **Learning ID**: `LEARN-EVO-greptimeteam-greptimedb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:08:06.442Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754086442",
    "title": "Asymmetric Sequence Serialization Invariant for Partial-Row Merges",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "greptimeteam-greptimedb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "388692409edc4477e5820703d7bf8d68e85d30ce6d729c6cdc0698f5692b4161"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:08:06.442Z"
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
  "auth_token": "4589e03061f5b3b54013076659abd8a4e7d25d8a50755c2b756138e154d0f41c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
