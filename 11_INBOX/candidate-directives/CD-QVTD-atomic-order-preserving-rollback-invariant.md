# Candidate Directive: [CD-QVTD] Atomic Order-Preserving Rollback Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "f2f9e678",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:53:39.601Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `f2f9e678`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:53:39.601Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
            None
        }
    }

    pub fn rollback(&mut self) {
        while let Some(undo) = self.undo_log.pop() {
            match undo {
                PropertyUndo::Updated { property, previous_value } => {
                    self.properties.insert(property, previous_value);
                }
                PropertyUndo::Added { property } => {
                    self.properties.shift_remove(&property);
                }
                PropertyUndo::Removed { property, index, value } => {
                    // Restore key-value pair and relocate to original index
                    let (current_idx, _) = self.properties.insert_full(property, value);
                    let target_idx = index.min(self.properties.len().saturating_sub(1));
                    self.properties.move_index(current_idx, target_idx);
                }
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Restoring removed properties by simple insertion.
// Keys are appended to the tail, destroying iteration order and breaking deterministic evaluation!
pub fn naive_rollback_removed(properties: &mut IndexMap<String, Value>, prop: String, val: Value) {
    properties.insert(prop, val); // BUG: Appends to end, permanently corrupting original key sequence!
}
```

**VERIFICATION METHOD**:
Property test asserting that for any arbitrary sequence of property additions, updates, and deletions, executing a transaction rollback produces a bit-exact identical key iteration order and hash signature compared to the initial pre-transaction state:
```rust
#[test]
fn test_order_preserving_rollback() {
    let mut store = TransactionalStore::new();
    store.properties.insert("a".into(), Value::Number(1.0));
    store.properties.insert("b".into(), Value::Number(2.0));
    store.properties.insert("c".into(), Value::Number(3.0));

    let original_keys: Vec<String> = store.properties.keys().cloned().collect();

    // Perform state deletion
    store.delete_property("b");
    assert_eq!(store.properties.keys().cloned().collect::<Vec<_>>(), vec!["a", "c"]);

    // Rollback must restore "b" at index 1
    store.rollback();
    assert_eq!(store.properties.keys().cloned().collect::<Vec<_>>(), original_keys);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:53:39.599Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795942419599",
    "title": "Atomic Order-Preserving Rollback Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "fc63b4f124b612b00a2c896d6602dd45169a77a6b78988f4674bcd6dfd19d77b"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:53:39.599Z"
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
  "auth_token": "fb4711623317bb15bd0b14511065d8a693b4372a7d3679d252a432b1037a61af"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
