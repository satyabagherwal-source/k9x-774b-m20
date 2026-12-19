# Candidate Directive: [CD-U3BL] Zero-Tolerance Lossy Byte Transcoding on Primary Database Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "shayanabbas1-dbdelve-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T09:01:33.945Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-shayanabbas1-dbdelve-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [shayanabbas1-dbdelve-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T09:01:33.945Z`  
> **Learning ID**: `LEARN-EVO-shayanabbas1-dbdelve-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: A database management client or ingestion pipeline MUST NOT replace uninterpretable raw binary or non-UTF-8 textual sequences with the Unicode Replacement Character (`U+FFFD` / ``) during preview or display parsing. If raw bytes violate UTF-8 string contracts, the driver MUST fail the read with exact cell coordinates (statement-relative row index and column identifier) OR maintain the unmodified underlying byte array intact.

**WHY**: Replacing malformed text bytes with `U+FFFD` silently mutates user data. If a user views a table containing Windows-1252, Latin-1, or corrupted binary sequences and subsequently clicks "Export", "Copy Row", "Copy DDL", or triggers a transactional writeback/update, the replacement character `U+FFFD` (`0xEF 0xBF 0xBD`) is permanently written back over the source bytes in the database or export artifact, causing silent, irreversible data corruption.

**WHEN TO APPLY**:
- Ingestion engines for databases that allow arbitrary byte storage in text columns (SQLite `TEXT`, MySQL `BLOB`/`VARCHAR` under permissive collations, Postgres `bytea` miscast as text).
- Serialization protocols, Arrow IPC pipelines, and data conversion boundaries.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified invariant from DBDelve db engine error handling
pub fn validate_utf8_cell(
    raw_bytes: &[u8],
    column_name: &str,
    statement_row_index: usize, // 1-based index relative to the executed statement
) -> Result<String, EngineError> {
    match std::str::from_utf8(raw_bytes) {
        Ok(valid_str) => Ok(valid_str.to_string()),
        Err(_) => {
            // Strictly refuse to inject U+FFFD. Fail with actionable location metadata.
            Err(EngineError::NonUtf8Text {
                column: column_name.to_string(),
                statement_row: statement_row_index,
                message: format!(
                    "The value in column '{column_name}', row {statement_row_index} of the rows \
                    this statement returned, is not valid UTF-8 text and cannot be displayed.",
                ),
            })
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Tolerant lossy replacement that corrupts write-backs and exports
pub fn decode_cell_lossy_bad(raw_bytes: &[u8]) -> String {
    // NEVER do this in a database client:
    String::from_utf8_lossy(raw_bytes).into_owned() 
    // Mutates "München" (in ISO-8859-1: 0x4D 0xFC 0x6E 0x63 0x68 0x65 0x6E)
    // into "Mnchen" (0x4D 0xEF 0xBF 0xBD 0x6E 0x63 0x68 0x65 0x6E).
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn text_that_is_not_utf8_names_its_row_and_refuses_lossy_coercion() {
    let bad_latin1_bytes = b"M\xFCnchen"; // Non-UTF-8 in UTF-8 decoder

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T09:01:34.161Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670894161",
    "title": "Zero-Tolerance Lossy Byte Transcoding on Primary Database Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "shayanabbas1-dbdelve-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a34eb1762215fa93fea29d8a01adc53cf468ceaf5ab78c2d8f65057322ee861b"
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
        "Harvested/verified timestamp recorded: 2026-12-19T09:01:34.161Z"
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
  "auth_token": "749b3aeb19fa7a8a68043026325b8ee97a9e2d26c3b154711c04fce7a6833907"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
