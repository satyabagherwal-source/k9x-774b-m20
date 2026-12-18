# Candidate Directive: [CD-BKLY] Defensive Defensive Model-Copy on Mutable Query Builders

<!-- PROVENANCE_START
{
  "source_repository": "lancedb/lancedb",
  "source_url": "https://github.com/lancedb/lancedb",
  "source_version": "92e68bc8",
  "license": "Apache-2.0",
  "timestamp": "2026-12-18T08:31:30.070Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-lancedb-lancedb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [lancedb/lancedb](https://github.com/lancedb/lancedb) (Revision: `92e68bc8`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-18T08:31:30.070Z`  
> **Learning ID**: `learn-github-lancedb-lancedb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any query builder or fluent API that accepts structured configuration objects (such as sort criteria, projection vectors, or filter expressions) MUST deep-copy or model-snapshot those objects at the intake boundary before storing them in internal query state.

**WHY**:
In dynamically typed or garbage-collected environments (e.g., Python, JavaScript), callers retain references to configuration objects passed to query builders. If the builder holds an un-isolated reference, subsequent post-construction mutations by the caller will retroactively alter in-flight, cached, or repeatedly executed query definitions, violating immutability and leading to non-deterministic execution plans and data corruption.

**WHEN TO APPLY**:
Apply in all SDK query builders, execution plan compilers, and configuration parameter intake methods where parameters are structured mutable objects (e.g., Pydantic models, dictionaries, lists, or custom dataclasses).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# File: python/python/lancedb/query.py
def _normalize_ordering_item(item: Any, index: int) -> ColumnOrdering:
    if isinstance(item, ColumnOrdering):
        if not item.column_name:
            raise ValueError(f"{prefix} has an empty column_name")
        # Explicitly decouple by creating a snapshot copy of the Pydantic model
        return item.model_copy()
    if isinstance(item, str):
        if not item:
            raise ValueError(f"{prefix} is an empty column name")
        return ColumnOrdering(column_name=item)
    raise TypeError(f"Invalid ordering item: {type(item)}")
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Storing mutable references directly
def _normalize_ordering_item(item: Any, index: int) -> ColumnOrdering:
    if isinstance(item, ColumnOrdering):
        # Leaking shared reference allows caller to mutate internal query builder state!
        return item 
```

**VERIFICATION METHOD**:
Execute an isolation regression test:
```python
def test_order_by_copies_column_ordering(mem_db):
    table = mem_db.create_table("test", [{"id": 2}, {"id": 1}])
    ordering = ColumnOrdering(column_name="id", ascending=True)
    query = table.search().order_by(ordering)
    assert [r["id"] for r in query.to_list()] == [1, 2]
    # Mutate original caller instance
    ordering.ascending = False
    # Verified: Query plan remains unchanged
    assert [r["id"] for r in query.to_list()] == [1, 2]
    assert [r["id"] for r in table.search().order_by(ordering).to_list()] == [2, 1]
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:31:30.070Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797582690070",
    "title": "Defensive Defensive Model-Copy on Mutable Query Builders",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "lancedb/lancedb",
    "source_uri": "https://github.com/lancedb/lancedb",
    "source_version": "HEAD",
    "content_hash": "55e769b6bb76489426630e843e6ab5794fb7bc29fa92193419241b1a322b6a4c"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:31:30.070Z"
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
  "auth_token": "a3c8a0cf9232be7073c51aa0bcdd19ee0a8a1584a0b5e99c57e2810da6df6602"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
