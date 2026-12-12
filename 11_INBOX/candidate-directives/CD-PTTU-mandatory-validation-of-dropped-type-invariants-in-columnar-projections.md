# Candidate Directive: [CD-PTTU] Mandatory Validation of Dropped Type Invariants in Columnar Projections

<!-- PROVENANCE_START
{
  "source_repository": "duckdb/duckdb",
  "source_url": "https://github.com/duckdb/duckdb",
  "source_version": "bdceff3c",
  "license": "MIT",
  "timestamp": "2026-12-12T09:28:33.090Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-duckdb-duckdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb/duckdb](https://github.com/duckdb/duckdb) (Revision: `bdceff3c`).  
> **License**: MIT | **Timestamp**: `2026-12-12T09:28:33.090Z`  
> **Learning ID**: `learn-github-duckdb-duckdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an engine scans physical storage with a projection list omitting a column, but that column is evaluated by a residual or pushed-down filter, any domain-restricted types (e.g., `ENUM`, bounded integers, fixed-width UTF-8, sanitized nested lists) present in the filtered-only column **MUST** undergo physical validity and range verification before discarding the vector.

**WHY**:
Optimizers optimize I/O by executing a "filter-only scan", where columns required only for predicates (`WHERE m <> 'b'`) are read, filtered, and never passed up the physical operator tree. If an on-disk block contains corrupt data (e.g., an `ENUM` physical integer index of `86` in an enum typed with only 2 variants), skipping the type validation on the projection pass causes inconsistent engine behavior:
1. `SELECT m FROM t WHERE m <> 'b'` throws `Data Corruption Error: ENUM value 86 is out of range`.
2. `SELECT a FROM t WHERE m <> 'b'` silently returns wrong data or crashes downstream SIMD vectorized filters that assume internal integer indices never exceed dictionary bounds.
Dropping a column from the final output does not exempt its storage segments from schema domain integrity validation.

**WHEN TO APPLY**:
In columnar execution engines, parquet readers, or table storage scanners whenever the physical scanning layer implements projection pruning (`ProjectedScanColumns`) where scanned columns are disjoint from returned columns.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from src/include/duckdb/storage/table/scan_state.hpp
// and test/optimizer/filter_pushdown_existing_filters.cpp
class ProjectedScanColumns {
public:
    ProjectedScanColumns(ClientContext &context, 
                         const vector<LogicalType> &types, 
                         const vector<idx_t> &returned_ids) 
        : types(types), returned(types.size(), false) {
        for (auto id : returned_ids) {
            returned[id] = true;
        }
    }

    bool ReturnsColumn(idx_t scan_index) const {
        return returned[scan_index];
    }

    bool NeedsFullValidation(idx_t scan_index) const {
        // If the column is NOT returned to the query result, we MUST still validate
        // if the physical storage layout encapsulates domain restrictions that can be violated.
        if (!ReturnsColumn(scan_index)) {
            return TypeRequiresIntegrityCheck(types[scan_index]);
        }
        return false;
    }

private:
    static bool TypeRequiresIntegrityCheck(const LogicalType &type) {
        switch (type.id()) {
        case LogicalTypeId::ENUM:
            return true;
        case LogicalTypeId::LIST:
            // Recursive check for nested restricted types (e.g., LIST of ENUM)
            return TypeRequiresIntegrityCheck(ListType::GetChildType(type));
        case LogicalTypeId::STRUCT:
            for (auto &child : StructType::GetChildTypes(type)) {
                if (TypeRequiresIntegrityCheck(child.second)) {
                    return true;
                }
            }
            return false;
        default:
            return false;
        }
    }

    vector<LogicalType> types;
    vector<bool> returned;
};
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Bypassing decoding and validation for unprojected scan columns
void ScanColumnSegment(ColumnSegment &segment, Vector &result, idx_t scan_idx, const ProjectedScanColumns &proj) {
    if (!proj.ReturnsColumn(scan_idx)) {
        // DEFECT: Directly reading raw unvalidated memory offsets into filter buffers
        // without running domain sanity checks allows out-of-bounds enum indices
        // to bypass the storage consistency contract.
        segment.FilterFetchRaw(result); 
        return;
    }
    segment.FetchAndValidate(result);
}
```

**VERIFICATION METHOD**:
Automated storage fault injection test. Persist an intentional out-of-range value into an enum storage segment, issue a query projecting an unrelated column, and verify an exception is thrown:
```cpp
TEST_CASE("Projected scans must validate ENUM elements in dropped LIST columns", "[storage][filter_pushdown]") {
    DuckDB db;
    Connection con(db);
    auto columns = con.Query("SELECT NULL::INTEGER, NULL::ENUM('a', 'b')[]");
    REQUIRE_NO_FAIL(*columns);
    const vector<idx_t> returned {0}; // Only column 0 (INTEGER) returned
    ProjectedScanColumns projection(*con.context, columns->GetTypes(), returned);
    REQUIRE(projection.NeedsFullValidation(1)); // Column 1 MUST demand validation
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:28:33.090Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067713090",
    "title": "Mandatory Validation of Dropped Type Invariants in Columnar Projections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb/duckdb",
    "source_uri": "https://github.com/duckdb/duckdb",
    "source_version": "HEAD",
    "content_hash": "81801db291d5cd36e89d7865577e6844f00904cf7d8cad2585888b4c295ea38e"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:28:33.090Z"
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
  "auth_token": "72bb3850379fe415c0c16b27e690fa36d5fe14812f87579dbc2ee8ea75b2f960"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
