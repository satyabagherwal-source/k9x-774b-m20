# Candidate Directive: [CD-4UXE] Arrow Physical Vector Null Invariant

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo-askgit-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-28T09:38:58.122Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-patrickdevivo-askgit-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo-askgit-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-28T09:38:58.122Z`  
> **Learning ID**: `LEARN-EVO-patrickdevivo-askgit-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When transforming Apache Arrow array data to output formats, consumer logic MUST check physical data type identity (`DataType::Null`) in addition to array-level validity bitmasks (`Array::is_null(row)`). Renderers and transformers MUST NOT rely solely on validity bitmasks when evaluating logical nullity.

**WHY**:
In Apache Arrow columnar specifications, a column whose logical type is `DataType::Null` represents a column of pure null values where all data buffers are absent. Calling `.is_null(row)` on a `NullArray` implementation can produce undefined behavior or fail to register true depending on whether an Arrow memory backend sets physical bitmap buffers for degenerate 0-bit arrays. Failing to evaluate `DataType::Null` leads to panics in scalar extractors (`array_value_to_string`, `.as_any()`) when downcasting memory buffers that do not exist.

**WHEN TO APPLY**:
Apply in any data-processing pipeline or engine interacting with Apache Arrow vector primitives, DataFusion, DuckDB Arrow integration, Polars, or PyArrow FFI bindings.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use duckdb::arrow::{array::Array, datatypes::DataType};

#[inline(always)]
pub fn is_cell_null(col: &dyn Array, row: usize) -> bool {
    matches!(col.data_type(), DataType::Null) || col.is_null(row)
}

pub fn render_cell_to_json(col: &dyn Array, row: usize) -> serde_json::Value {
    if is_cell_null(col, row) {
        return serde_json::Value::Null;
    }
    // Safe to downcast to typed arrays:
    match col.data_type() {
        DataType::Utf8 => {
            let str_array = col.as_any().downcast_ref::<duckdb::arrow::array::StringArray>()
                .expect("verified Utf8 type");
            serde_json::Value::String(str_array.value(row).to_string())
        }
        _ => serde_json::Value::Null,
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Direct validity mask check without checking DataType::Null
pub fn render_cell_flawed(col: &dyn Array, row: usize) -> String {
    // When col is DataType::Null, is_null(row) may return true or false depending on validity buffer initialization,
    // and downcasting col.as_any() will panic or fail violently.
    if col.is_null(row) {
        return "NULL".to_string();
    }
    col.as_any().downcast_ref::<duckdb::arrow::array::StringArray>().unwrap().value(row).into()
}
```

**VERIFICATION METHOD**:
Construct an Arrow `RecordBatch` containing a projected literal `SELECT NULL AS empty_col;`. Run all renderer serialization formats (JSON, JSONL, Markdown, CSV, TSV) through unit tests asserting that no panics occur and that output renders as empty string or `"null"`.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:38:58.318Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798450738318",
    "title": "Arrow Physical Vector Null Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo-askgit-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "119988ddc77167f7c5eb9f18eb24200815f13cfe6a1279e14f33fce14e879fca"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:38:58.319Z"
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
  "auth_token": "7cc2fd86a6350997c504d73ab96e0a18ffeae2793957fa4fedaf3c284aadc2ef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
