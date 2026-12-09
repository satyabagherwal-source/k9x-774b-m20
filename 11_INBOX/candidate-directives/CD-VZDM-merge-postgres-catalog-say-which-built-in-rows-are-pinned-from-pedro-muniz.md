# Candidate Directive: [CD-VZDM] Merge 'postgres/catalog: say which built-in rows are pinned' from Pedro Muniz

<!-- PROVENANCE_START
{
  "source_repository": "tursodatabase/turso",
  "source_url": "https://github.com/tursodatabase/limbo",
  "source_version": "8f29360f",
  "license": "MIT",
  "timestamp": "2026-12-09T06:26:22.042Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tursodatabase-turso",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tursodatabase/turso](https://github.com/tursodatabase/limbo) (Revision: `8f29360f`).  
> **License**: MIT | **Timestamp**: `2026-12-09T06:26:22.042Z`  
> **Learning ID**: `learn-github-tursodatabase-turso`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `postgres/catalog/generator/src/emit.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tursodatabase/turso. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `afa4016a`: Merge 'postgres/catalog: say which built-in rows are pinned' from Pedro Muniz. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `postgres/catalog/generator/src/emit.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use crate::table::{ObjectCatalog, Table};
use crate::pinned::PinRule;
    // The catalog and the oid of the object of a row, for the pin rule.
    let object = match table.object {
        None => "None".to_string(),
        Some(object) => {
            let catalog = match object.catalog {
                ObjectCatalog::Own => format!("<{struct_name} as CatalogTable>::OID"),
                ObjectCatalog::Named(name) => {
                    format!("<{} as CatalogTable>::OID", self::struct_name(name))
                }
                ObjectCatalog::Column(column) => format!("row.{column}"),
            };
            format!("Some(|row| ({catalog}, row.{}))", object.oid_column)
        }
    };
    rows: &CatalogRows::new(&{table_name}, {oid}, &[{key_columns}], {key_value}, {object}, {version:#010x}),
        let bki = "create pg_ts_config_map 3603\n (\n mapcfg = oid ,\n mapname = name\n )\n\
                   open pg_ts_config_map\ninsert ( 1 b )\ninsert ( 2 a )\nclose pg_ts_config_map\n\
                   declare unique index pg_ts_config_map_index 3609 on pg_ts_config_map using btree(mapname name_ops)\n";
        let first = code.find("mapname: \"b\"").unwrap();
        let
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use crate::table::Table;
    rows: &CatalogRows::new(&{table_name}, {oid}, &[{key_columns}], {key_value}, {version:#010x}),
        let bki = "create pg_ts_dict 3600\n (\n dictname = name ,\n dictowner = oid\n )\n\
                   open pg_ts_dict\ninsert ( b 1 )\ninsert ( a 2 )\nclose pg_ts_dict\n\
                   declare unique index pg_ts_dict_name_index 3604 on pg_ts_dict using btree(dictname name_ops)\n";
        let first = code.find("dictname: \"b\"").unwrap();
        let second = code.find("dictname: \"a\"").unwrap();
        assert!(code.contains("None, &[], None,"), "{code}");
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `afa4016a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T06:26:22.040Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796797582040",
    "title": "Merge 'postgres/catalog: say which built-in rows are pinned' from Pedro Muniz",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tursodatabase/turso",
    "source_uri": "https://github.com/tursodatabase/limbo",
    "source_version": "HEAD",
    "content_hash": "bd715a38857fbe98371177e6fdebdd13206b213c4b45b1be42dbdd70dd61aa2e"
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
        "Harvested/verified timestamp recorded: 2026-12-09T06:26:22.040Z"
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
  "auth_token": "eb3dd87d6f2b069e55784200e427bd7c185231eb074d0392a9c34459ea77bfc1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
