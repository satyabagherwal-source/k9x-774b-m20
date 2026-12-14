# Candidate Directive: [CD-9SU4] The Synthetic Projected Column Row-Carrier Invariant

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:23:22.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:23:22.504Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:23:26.521Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797236606521",
    "title": "The Synthetic Projected Column Row-Carrier Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "starrocks-starrocks-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "36d02a3b3822da6b79baa21efb76ea075b7e4a5e25e4d07b353f5d8ee68af684"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:23:26.522Z"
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
  "auth_token": "5d4501a484cab76278cfbe151cbad8e0e877eb97751eced0a637d5a726640ca2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
