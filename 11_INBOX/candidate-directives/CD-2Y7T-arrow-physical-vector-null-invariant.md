# Candidate Directive: [CD-2Y7T] Arrow Physical Vector Null Invariant

<!-- PROVENANCE_START
{
  "source_repository": "patrickdevivo/askgit",
  "source_url": "https://github.com/patrickdevivo/askgit",
  "source_version": "cd0d10e7",
  "license": "MIT",
  "timestamp": "2026-12-28T09:37:29.273Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-patrickdevivo-askgit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [patrickdevivo/askgit](https://github.com/patrickdevivo/askgit) (Revision: `cd0d10e7`).  
> **License**: MIT | **Timestamp**: `2026-12-28T09:37:29.273Z`  
> **Learning ID**: `learn-github-patrickdevivo-askgit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-28T09:37:29.271Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798450649271",
    "title": "Arrow Physical Vector Null Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "patrickdevivo/askgit",
    "source_uri": "https://github.com/patrickdevivo/askgit",
    "source_version": "HEAD",
    "content_hash": "3fb24ae0c39296e6ba99e8f8f2f4ffbdef14d513383910f996e14ae8b44344e6"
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
        "Harvested/verified timestamp recorded: 2026-12-28T09:37:29.271Z"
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
  "auth_token": "52d423a5e137c7196f0fff92d39321cbb23582eb426c843d454072c09df2ec2f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
