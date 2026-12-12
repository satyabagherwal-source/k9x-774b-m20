# Candidate Directive: [CD-R4QZ] Open-Addressing Hash Table Shift-Deletion Invariant Under Quadratic/Linear Probing

<!-- PROVENANCE_START
{
  "source_repository": "duckdb-duckdb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T09:29:33.758Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-duckdb-duckdb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb-duckdb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T09:29:33.758Z`  
> **Learning ID**: `LEARN-EVO-duckdb-duckdb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing an open-addressing hash table with linear probing that uses value displacement instead of tombstones (such as in-memory state tracking for frequent items or approx-top-k sketches), an element deletion **MUST** shift subsequent cluster elements back toward their natural hash slots using circular distance modulo arithmetic. The backward shift loop **MUST NOT** terminate until an empty slot is encountered or an element whose natural hash slot already equals or precedes the target slot is found.

**WHY**:
Tombstones degrade performance in memory-constrained streaming aggregates (such as `approx_top_k` using the Space-Saving algorithm) by consuming lookup capacity and requiring table re-hashes. If an entry is removed and cleared to `0` without backward-shifting the downstream collision chain, subsequent probes searching for keys placed after that entry via collision resolution will hit the `0` slot and prematurely terminate, reporting that a key does not exist when it is physically present in the table. Furthermore, naive backward shifting without circular modular distance comparison (`((next - home) & mask) >= ((next - pos) & mask)`) moves keys across the probe barrier incorrectly, breaking lookup idempotency and triggering infinite probe loops.

**WHEN TO APPLY**:
In all high-performance, tombstone-free open-addressing hash sets, hash maps, and frequency filters built on fixed-size arenas or cache-conscious contiguous arrays.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// Verified pattern derived from extension/core_functions/aggregate/holistic/approx_top_k.cpp
void Erase(const ApproxTopKValue &value) {
    const auto id = SlotId(value) + 1;
    idx_t pos = value.str_val.hash & lookup_mask;
    
    // 1. Locate the item in the probe chain
    while (lookup[pos] != id) {
        if (lookup[pos] == 0) {
            throw InternalException("approx_top_k: erased value is not in the lookup table");
        }
        pos = (pos + 1) & lookup_mask;
    }
    
    // 2. Mark initial slot empty
    lookup[pos] = 0;
    lookup_count--;
    
    // 3. Backward shift cluster elements to maintain probe continuity
    for (idx_t next = (pos + 1) & lookup_mask; lookup[next] != 0; next = (next + 1) & lookup_mask) {
        const idx_t home = stored_values[lookup[next] - 1].str_val.hash & lookup_mask;
        // Circular modular distance verification:
        // Does 'home' lie outside the interval (pos, next]?
        if (((next - home) & lookup_mask) >= ((next - pos) & lookup_mask)) {
            lookup[pos] = lookup[next];
            lookup[next] = 0;
            pos = next; // New vacant slot to fill
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Zeroing slot without shifting, or shifting without distance validation
void EraseBad(const ApproxTopKValue &value) {
    idx_t pos = value.str_val.hash & lookup_mask;
    while (lookup[pos] != SlotId(value) + 1) {
        pos = (pos + 1) & lookup_mask;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:29:33.898Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067773898",
    "title": "Open-Addressing Hash Table Shift-Deletion Invariant Under Quadratic/Linear Probing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb-duckdb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "b09fc3670ec153b3088a487645c78f28e8aafac4f4ed96a613af1f9188b549b3"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:29:33.898Z"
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
  "auth_token": "f9f230cb84ab05823d29333c1e6054ea06205fa1e2c877de40ab3b730134e7e6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
