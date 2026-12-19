# Candidate Directive: [CD-CXG4] Vectorized Column Variant Unwrapping Invariant

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "ad8eb220",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T09:16:13.012Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `ad8eb220`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T09:16:13.012Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    ASSERT_OK(col->next_batch(&bare_count, bare_dst.get()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:16:13.010Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797671773010",
    "title": "Vectorized Column Variant Unwrapping Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "4d4baddd28278d605767cea8a4264763c84b8c2b9aeb5dceb6edfc4169810d93"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:16:13.010Z"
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
  "auth_token": "cdf975e67a1bfdcbaa965b2dce7bbd6308f53bff0202f907268ce2b9ac352b6f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
