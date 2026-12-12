# Candidate Directive: [CD-PTTV] Open-Addressing Hash Table Shift-Deletion Invariant Under Quadratic/Linear Probing

<!-- PROVENANCE_START
{
  "source_repository": "duckdb/duckdb",
  "source_url": "https://github.com/duckdb/duckdb",
  "source_version": "bdceff3c",
  "license": "MIT",
  "timestamp": "2026-12-12T09:28:33.091Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-duckdb-duckdb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [duckdb/duckdb](https://github.com/duckdb/duckdb) (Revision: `bdceff3c`).  
> **License**: MIT | **Timestamp**: `2026-12-12T09:28:33.091Z`  
> **Learning ID**: `learn-github-duckdb-duckdb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    }
    // DEFECT: Leaves an empty hole (0). Any key hashed to 'pos' that collided
    // and was stored at 'pos + 1' can never be found again!
    lookup[pos] = 0; 
    lookup_count--;
}
```

**VERIFICATION METHOD**:
Invariant unit testing: Insert $N$ distinct items designed to hash to identical base slots (`hash & mask == 0`), erase alternating elements, and verify via assertions that every remaining un-erased key continues to probe successfully.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T09:28:33.090Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797067713090",
    "title": "Open-Addressing Hash Table Shift-Deletion Invariant Under Quadratic/Linear Probing",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "duckdb/duckdb",
    "source_uri": "https://github.com/duckdb/duckdb",
    "source_version": "HEAD",
    "content_hash": "f71e5c606664059fb706bd35fb8ebe18ed26fefc6ac561ad8b878057d32f301e"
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
        "Harvested/verified timestamp recorded: 2026-12-12T09:28:33.090Z"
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
  "auth_token": "964a2cf9fb0bcf49f4112c4ffde0d22c70959b6e17db8b5a6914aa9531864447"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
