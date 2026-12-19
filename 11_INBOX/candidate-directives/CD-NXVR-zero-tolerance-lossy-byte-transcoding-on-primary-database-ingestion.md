# Candidate Directive: [CD-NXVR] Zero-Tolerance Lossy Byte Transcoding on Primary Database Ingestion

<!-- PROVENANCE_START
{
  "source_repository": "ShayanAbbas1/dbdelve",
  "source_url": "https://github.com/ShayanAbbas1/dbdelve",
  "source_version": "ed6b6dee",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:56:47.175Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-shayanabbas1-dbdelve",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ShayanAbbas1/dbdelve](https://github.com/ShayanAbbas1/dbdelve) (Revision: `ed6b6dee`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:56:47.175Z`  
> **Learning ID**: `learn-github-shayanabbas1-dbdelve`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    let res = validate_utf8_cell(bad_latin1_bytes, "city", 42);
    match res {
        Err(EngineError::NonUtf8Text { column, statement_row, message }) => {
            assert_eq!(column, "city");
            assert_eq!(statement_row, 42);
            assert!(message.contains("row 42"));
            assert!(!message.contains('\u{FFFD}'));
        }
        Ok(_) => panic!("Must never decode invalid UTF-8 without error"),
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:56:47.175Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797670607175",
    "title": "Zero-Tolerance Lossy Byte Transcoding on Primary Database Ingestion",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ShayanAbbas1/dbdelve",
    "source_uri": "https://github.com/ShayanAbbas1/dbdelve",
    "source_version": "HEAD",
    "content_hash": "d0c3d5fd9e4aa1623494ac4ceaff82c9698fe80249f0c5fcde335c55b71e90e5"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:56:47.175Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "4d2779338f8f171d0383b033a5bcddd3b246de97ead88a63d2deb7ed26e60b8c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
