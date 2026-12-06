# Candidate Directive: [CD-TRPN] extensions): an unreadable panel script no longer blocks the others

<!-- PROVENANCE_START
{
  "source_repository": "neuralnomadsai-codenomad-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T13:05:32.373Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuralnomadsai-codenomad-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuralnomadsai-codenomad-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T13:05:32.373Z`  
> **Learning ID**: `LEARN-EVO-neuralnomadsai-codenomad-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/server-rs/src/extensions/scripts.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in NeuralNomadsAI/CodeNomad. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `75a469cc`: extensions): an unreadable panel script no longer blocks the others. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/server-rs/src/extensions/scripts.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The stored records as written, including those this version cannot run.
fn stored(app: &App) -> Result<Vec<Value>, Failure> {
    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
        .map_err(|_| UNAVAILABLE)?;
    match (data["version"].as_u64(), data["records"].as_array()) {
        (Some(1), Some(records)) if records.len() <= 32 => Ok(records.clone()),
        _ => Err(UNAVAILABLE),
    }
}

/// A stored record this version runs. An older (Luau) or a newer package is not one: it stays
/// hidden and kept, so that it never takes the other packages down with it.
fn known(raw: &Value) -> Option<Record> {
    let row: Record = serde_json::from_value(raw.clone()).ok()?;
    let files = has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name));
    (valid_manifest(&row.manifest) && digest(&row.digest) && files).then_some(row)
    let rows: Vec<Record> = stored(app)?.iter().filter_map(known).collect();
    let unique = rows.iter().all(|row| ids.insert(row.manifest.id.as_str()));
    drop(ids);
    if unique { Ok(rows) } else { Err(UNAVAILABLE) }
}

/// Writes `records` beside the stored ones this version c
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
static LEGACY_LUAU_MODULE: LazyLock<Regex> = LazyLock::new(|| Regex::new(r"^[a-z][a-z0-9_-]{0,39}\.luau$").unwrap());
fn is_legacy_luau(files: &BTreeMap<String, String>) -> bool {
    files.contains_key("init.luau") && files.keys().all(|name| LEGACY_LUAU_MODULE.is_match(name))
    #[derive(Deserialize)]
    #[serde(deny_unknown_fields)]
    struct Store {
        version: u8,
        records: Vec<Record>,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T13:05:32.549Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796562332549",
    "title": "extensions): an unreadable panel script no longer blocks the others",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "neuralnomadsai-codenomad-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b8e25e7d235c07c70f2a0b00f05590175604153c68ddbc1c3d9cf1428b42bf84"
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
        "Harvested/verified timestamp recorded: 2026-12-06T13:05:32.550Z"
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
  "auth_token": "0829837bafd882f9c33507a252ca1e1ddd5650480f35a45bf6f6224805f80270"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
