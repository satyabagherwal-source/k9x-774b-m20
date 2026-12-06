# Candidate Directive: [CD-TL14] an unreadable panel script no longer blocks the others

<!-- PROVENANCE_START
{
  "source_repository": "NeuralNomadsAI/CodeNomad",
  "source_url": "https://github.com/NeuralNomadsAI/CodeNomad",
  "source_version": "218b850e",
  "license": "MIT",
  "timestamp": "2026-12-06T13:05:23.896Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-neuralnomadsai-codenomad",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NeuralNomadsAI/CodeNomad](https://github.com/NeuralNomadsAI/CodeNomad) (Revision: `218b850e`).  
> **License**: MIT | **Timestamp**: `2026-12-06T13:05:23.896Z`  
> **Learning ID**: `learn-github-neuralnomadsai-codenomad`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    }
    let data = storage::read_bounded(&app.data.join(STORE), json!({"version":1,"records":[]}), STORE_LIMIT)
        .map_err(|_| UNAVAILABLE)?;
    let parsed: Store = serde_json::from_value(data).map_err(|_| UNAVAILABLE)?;
    let sound = parsed.version == 1
        && parsed.records.len() <= 32
        && parsed.records.iter().all(|row| {
            let valid_files = (has_entry(&row.files) && row.files.keys().all(|name| MODULE.is_match(name)))
                || is_legacy_luau(&row.files);
            valid_manifest(&row.manifest) && digest(&row.digest) && valid_files && ids.insert(row.manifest.id.as_str())
        });
    if sound {
        Ok(parsed.records.into_iter().filter(|row| !is_legacy_luau(&row.files)).collect())
    } else {
        Err(UNAVAILABLE)
    let val
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `75a469cc` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T13:05:23.894Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796562323894",
    "title": "an unreadable panel script no longer blocks the others",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NeuralNomadsAI/CodeNomad",
    "source_uri": "https://github.com/NeuralNomadsAI/CodeNomad",
    "source_version": "HEAD",
    "content_hash": "81c249cd337ef13930a64ca2f67f596b6294834244c264b9b42f4bb168f64dd5"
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
        "Harvested/verified timestamp recorded: 2026-12-06T13:05:23.894Z"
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
  "auth_token": "d63fb50e1e415d3588a0e34513f893a0aee9599bfa0c1f9eda2ac6bca58417ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
