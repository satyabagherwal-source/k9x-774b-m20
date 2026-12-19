# Candidate Directive: [CD-FOSS] Vectorized Column Variant Unwrapping Invariant

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:18:21.605Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:18:21.605Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When validating or downcasting a polymorphic column destination (`Column*`) in vectorized readers or storage iterators, code MUST NOT assume non-nullability or query-side nullable wrappers directly via direct downcast; it MUST peel the container layers using canonical wrapper inspectors (`ColumnHelper::get_data_column`) while explicitly validating nullability parity and constant constraints.

**WHY**:
In vectorized execution engines, columns frequently transition between `NullableColumn`, `ConstColumn`, and bare concrete types (e.g., `GeoColumn`, `BinaryColumn`, `Int32Column`) depending on schema definition, projection pushes, and SIMD batch materialization. Assuming that a target column is wrapped inside a `NullableColumn` causes a `dynamic_cast` to return `nullptr` when the table column is defined as `NOT NULL`. This leads to silent destination descriptor mismatches, unhandled fatal branch assertions, or segment scan aborts.

**WHEN TO APPLY**:
Apply in any vectorized columnar storage engine (C++, Rust) during block iteration, iterator binding, and type-check phases where physical storage column schemas intersect with projection batch buffers.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern from be/src/storage/rowset/scalar_column_iterator.cpp
bool ScalarColumnIterator::_geo_destination_matches(const Column* dst) const {
    if (descriptor == nullptr) {
        return true;
    }
    // 1. Guard against constant columns and nullability violations
    if (dst->is_constant() || (_reader->is_nullable() && !dst->is_nullable())) {
        return false;
    }
    // 2. Unpack underlying concrete data column regardless of whether dst is wrapped in NullableColumn
    const auto* geo = dynamic_cast<const GeoColumn*>(ColumnHelper::get_data_column(dst));
    
    // 3. Match logical spatial/geometric descriptor contracts
    return geo != nullptr && geo->descriptor().type == *descriptor;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Blindly assumes destination column is wrapped in NullableColumn!
// Fails completely when reading a schema where the column is NOT NULL.
bool ScalarColumnIterator::_geo_destination_matches_bad(const Column* dst) const {
    if (descriptor == nullptr) return true;
    const auto* nullable = dynamic_cast<const NullableColumn*>(dst);
    // BUG: If dst is a non-nullable GeoColumn, nullable is nullptr, and geo becomes nullptr!
    const auto* geo = nullable == nullptr ? nullptr : dynamic_cast<const GeoColumn*>(nullable->data_column_raw_ptr());
    return geo != nullptr && geo->descriptor().type == *descriptor;
}
```

**VERIFICATION METHOD**:
Enforce dynamic analysis via unit test suites compiling with undefined behavior sanitizers (`UBSan`) and Google Test Death Tests checking for descriptor matching when reading non-nullable tables:
```cpp
TEST_F(SegmentReaderWriterTest, non_nullable_geo_plain_v2_scan_and_rowids) {
    // Assert non-nullable column read does not trip descriptor mismatch assertions
    auto bare_dst = GeoColumn::create(GeoColumnDescriptor{descriptor});
    ASSERT_OK(col->seek_to_first());
    size_t bare_count = 1;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:18:21.771Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671901771",
    "title": "Vectorized Column Variant Unwrapping Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "starrocks-starrocks-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "11cfd1cda13c1c7eadc82fba0477dee848d38b14e505b54653e664d681854025"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:18:21.771Z"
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
  "auth_token": "4bda300c2842776462a32ac674f8c6bba76da0297b780993cdefc0ef42a900b5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
