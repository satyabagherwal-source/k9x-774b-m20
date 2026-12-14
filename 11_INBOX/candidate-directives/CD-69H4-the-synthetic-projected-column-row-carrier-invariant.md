# Candidate Directive: [CD-69H4] The Synthetic Projected Column Row-Carrier Invariant

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "bd1cae93",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T08:20:41.464Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `bd1cae93`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T08:20:41.464Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an optimization layer prunes unread physical storage columns from an execution scan, if all projected output slots are synthetic, virtual, or generated downstream of the physical storage reader, the query planner MUST preserve at least one materialized physical storage column with the smallest footprint as an active "row carrier" and MUST NOT mark all storage columns as unused.

**WHY**:
Physical vectorized storage readers (e.g., segment iterators, Parquet/ORC strip readers) utilize column chunk presence to track row iteration, batch boundary sizing, block progress, and chunk generation. If an execution optimizer detects that downstream expressions only require synthetic or post-read computed attributes (such as approximate nearest neighbor [ANN] vector distances, row counters, or virtual row IDs) and prunes all real columns (`unused_output_column_ids == all_columns`), the storage reader creates zero physical column iterators. This results in empty chunks (`num_rows = 0`), silently dropping rows, hanging scans, or causing internal schema assertion failures.

**WHEN TO APPLY**:
- Columnar storage execution engines (OLAP engines, Parquet/Arrow readers, DuckDB extensions).
- Compilers where column pruning (projection pushdown) interfaces with post-scan generated expressions (vector distance computations, generated virtual columns, pseudo-columns).

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Backend Scan Initialization Invariant (C++20)
Status StorageScanChunkSource::init_scanner_columns(
        const std::vector<SlotDescriptor*>& slots,
        const TabletSchema& tablet_schema,
        std::unordered_set<uint32_t>& unused_output_column_ids,
        bool is_synthetic_post_read_query,
        SlotId synthetic_slot_id) {

    auto is_synthetic = [&](const SlotDescriptor* slot) -> bool {
        return is_synthetic_post_read_query && (slot->id() == synthetic_slot_id);
    };

    if (std::any_of(slots.begin(), slots.end(), is_synthetic)) {
        int32_t carrier_col_idx = -1;
        bool has_real_output = false;

        for (const auto* slot : slots) {
            const int32_t index = is_synthetic(slot) ? -1 : tablet_schema.field_index(slot->col_name());
            if (index < 0) {
                continue;
            }
            // Check if there is already a real column being emitted
            if (!unused_output_column_ids.contains(static_cast<uint32_t>(index))) {
                has_real_output = true;
                break;
            }
            // Retain the column with the lowest index (or lowest byte size) as carrier
            carrier_col_idx = (carrier_col_idx < 0) ? index : std::min(carrier_col_idx, index);
        }

        // If no real storage column is emitted to downstream, un-prune the carrier
        if (!has_real_output && carrier_col_idx >= 0) {
            unused_output_column_ids.erase(static_cast<uint32_t>(carrier_col_idx));
        }
    }

    // Normal column iterator binding continues...
    return Status::OK();
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Blindly marking all unused columns based solely on query projection
void setUnusedColumns(ScanNode scanNode, Set<Integer> requiredColumns) {
    // BUG: If requiredColumns only has synthetic columns (e.g., ANN distance, count(*)),
    // physical storage columns are entirely pruned!
    Set<Integer> unused = new HashSet<>(scanNode.getAllColumnIds());
    unused.removeAll(requiredColumns);
    scanNode.setUnusedOutputColumnIds(unused); // Physical schema is empty!
}
```

**VERIFICATION METHOD**:
Verify with a test asserting non-empty storage reader columns when executing distance-only or count-only projections:
```cpp
TEST_F(ScanOperatorTest, test_synthetic_distance_retains_row_carrier) {
    std::unordered_set<uint32_t> unused_cols = {1, 2}; // k2, v1 marked unused
    auto remaining_unused = init_scanner_columns(unused_cols, /*synthetic=*/true);
    // Column 1 (smallest id) MUST be retained as carrier
    EXPECT_TRUE(remaining_unused.find(1) == remaining_unused.end());
    EXPECT_TRUE(remaining_unused.find(2) != remaining_unused.end());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:20:41.461Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797236441461",
    "title": "The Synthetic Projected Column Row-Carrier Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "f71da7ed6a01d1e1ff788a5f5cdd027dad1e753d4bd19628b814f16f4ce77864"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:20:41.462Z"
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
  "auth_token": "b6644fccac880c0a885fa15131df902778f8f6505726a7bc1efe95e32da91964"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
