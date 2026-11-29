# Candidate Directive: [CD-SM66] Atomic Order-Preserving Rollback Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-11-29T08:55:00.265Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-11-29T08:55:00.265Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an in-memory transactional key-value or property store that relies on insertion-ordered dictionaries (`IndexMap`), mutations that insert or remove entries MUST capture both the prior value and its structural insertion index. On transaction rollback, entries MUST NOT merely be re-inserted at the tail; they MUST be re-indexed to their exact pre-mutation ordinal position using `insert_full` combined with `move_index`.

**WHY**:
Re-inserting restored elements at the end of an ordered dictionary mutates object key iteration order (`Object.keys()`, `for..in`, shape hashing). In declarative engines and serialization round-trips, altered key orders invalidate AST caches, break deterministic hash keys, cause false-positive graph dirty invalidations, and destabilize neuro-symbolic reasoning agents relying on predictable schema shapes.

**WHEN TO APPLY**:
Any state engine, interpreter memory model, graph database, or AST manipulation system using ordered collections (Rust `indexmap::IndexMap`, Python 3.7+ `dict`, JavaScript `Map`/object key order) featuring transactional rollback or undo logs.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use indexmap::IndexMap;

#[derive(Debug, Clone, PartialEq)]
pub enum Value {
    String(String),
    Number(f64),
}

#[derive(Debug, Clone)]
pub enum PropertyUndo {
    Updated { property: String, previous_value: Value },
    Added { property: String },
    Removed { property: String, index: usize, value: Value },
}

pub struct TransactionalStore {
    properties: IndexMap<String, Value>,
    undo_log: Vec<PropertyUndo>,
}

impl TransactionalStore {
    pub fn new() -> Self {
        Self {
            properties: IndexMap::new(),
            undo_log: Vec::new(),
        }
    }

    pub fn delete_property(&mut self, property: &str) -> Option<Value> {
        // Shift remove preserves relative order of remaining items, but records exact slot
        if let Some((index, key, value)) = self.properties.shift_remove_full(property) {
            self.undo_log.push(PropertyUndo::Removed {
                property: key,
                index,
                value: value.clone(),
            });
            Some(value)
        } else {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:55:00.411Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795942500410",
    "title": "Atomic Order-Preserving Rollback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5b64d3f04fcfc4b1f18a903be5bface2710e945758db27db7f13668538f3ef2e"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-11-29T08:55:00.411Z"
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
  "auth_token": "293f8f8b6a9aba936367f94862ea823a22283feb54ab602cee075ed54f9ca528"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
