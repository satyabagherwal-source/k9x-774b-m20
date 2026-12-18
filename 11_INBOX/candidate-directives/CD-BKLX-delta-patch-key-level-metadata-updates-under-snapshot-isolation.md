# Candidate Directive: [CD-BKLX] Delta-Patch Key-Level Metadata Updates Under Snapshot Isolation

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "92e68bc8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:30.069Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `92e68bc8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:30.069Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When persisting schema or metadata modifications to an MVCC-backed storage catalog, you MUST compute and commit delta-level patches for specific targeted keys rather than cloning, mutating, and replacing the entire metadata map across read snapshots.

**WHY**:
In multi-version storage systems, fetching a schema snapshot in Read Phase 1, modifying a key locally, and issuing a full replace (`replace_field_metadata`) against a newly acquired snapshot in Write Phase 2 creates a Time-of-Check to Time-of-Use (TOCTOU) race condition. Any metadata written to the catalog by concurrent transactions between Phase 1 and Phase 2 is silently clobbered and lost.

**WHEN TO APPLY**:
Apply in any distributed or embedded database, storage layer, or transactional system (e.g., Lance, Delta Lake, Iceberg, Arrow Catalog) whenever schema attributes, column tags, primary keys, or configuration dictionaries are updated on existing tables.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// File: rust/lancedb/src/table/primary_key.rs
// Commit against a single consistent snapshot using granular delta edits
pub(super) async fn set_unenforced_primary_key(
    table: &NativeTable,
    columns: &[&str],
) -> Result<()> {
    table.dataset.ensure_mutable()?;

    // 1. Acquire the target dataset snapshot once
    let mut dataset = (*table.dataset.get().await?).clone();
    
    // 2. Validate against that exact snapshot and extract field ID
    let field_id = validate(dataset.schema(), columns)?.id;

    // 3. Atomically register key-level delta updates without replacing whole metadata map
    // install_edit() returns iterable of (Key, Option<Value>) representing set/unset
    dataset
        .update_field_metadata()
        .update(field_id, install_edit())?
        .await?;

    // 4. Update the cached handle
    table.dataset.update(dataset);
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Read-modify-write on full metadata map across independent reads
let updates = {
    let dataset = table.dataset.get().await?; // Read 1
    let field = validate(dataset.schema(), columns)?;
    let mut metadata = field.metadata.clone();
    metadata.insert(KEY.into(), VAL.into()); // Clones entire map!
    vec![(field.id as u32, metadata)]
};
// Read 2 clobbers any metadata added between Read 1 and Read 2!
let mut dataset = (*table.dataset.get().await?).clone(); 
dataset.replace_field_metadata(updates).await?;
```

**VERIFICATION METHOD**:
Verify with a concurrent metadata mutation test: instantiate an embedded table, attach custom field metadata (`"app.caption": "Identifier"`), invoke `set_unenforced_primary_key`, inspect the committed `Operation::UpdateConfig` transaction, and assert that `edit.replace == false` and the custom metadata persists.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:30.067Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582690067",
    "title": "Delta-Patch Key-Level Metadata Updates Under Snapshot Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lancedb/lancedb",
    "source_uri": "https://github.com/lancedb/lancedb",
    "source_version": "HEAD",
    "content_hash": "682b6d2046a08b8aa7360f48f618449369748ed97ca73d107dc05af85eaebcd5"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:30.067Z"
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
  "auth_token": "08ae338e3a0c3eee1aaba50ee8179816b972694ac0849a50d825e155158fc01b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
