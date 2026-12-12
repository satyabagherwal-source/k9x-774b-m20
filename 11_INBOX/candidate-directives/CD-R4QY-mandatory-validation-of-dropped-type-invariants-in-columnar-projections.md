# Candidate Directive: [CD-R4QY] Mandatory Validation of Dropped Type Invariants in Columnar Projections

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:29:33.758Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:29:33.758Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:29:33.898Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067773898",
    "title": "Mandatory Validation of Dropped Type Invariants in Columnar Projections",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb-duckdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cb72dd65cec95c32bf8c8e1528f7503ef9014840b485a4fa8fd2980b61e2b197"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:29:33.898Z"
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
  "auth_token": "5b6acb021ff514b3115a7ac2b7bebc449e88d48d76e0dd1b495b6e53c20bfaac"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
