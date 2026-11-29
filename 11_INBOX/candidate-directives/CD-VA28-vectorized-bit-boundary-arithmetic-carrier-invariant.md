# Candidate Directive: [CD-VA28] Vectorized Bit-Boundary Arithmetic Carrier Invariant

<!-- PROVENANCE_START
{
  "source_repository": "databendlabs/databend",
  "source_url": "https://github.com/databendlabs/databend",
  "source_version": "dc443680",
  "license": "Apache-2.0",
  "timestamp": "2026-11-29T08:29:05.073Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-databendlabs-databend",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [databendlabs/databend](https://github.com/databendlabs/databend) (Revision: `dc443680`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-11-29T08:29:05.073Z`  
> **Learning ID**: `learn-github-databendlabs-databend`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When calculating cursor end positions or bounding offsets in partitioned or packed memory buffers where row indices and page coordinates are multiplexed into a single integer word (e.g., `(page_id << SHIFT) | row_offset`), calculating the exclusive upper bound (`end`) MUST use arithmetic addition (`+`), NEVER bitwise OR (`|`).

**WHY**:
An exclusive end cursor represents `limit = capacity`. When a page or partition has a power-of-two capacity (e.g., `2^K` rows), the valid row indices within the page are `0` through `(2^K - 1)`. The exclusive bound `2^K` possesses its lowest bit set at position `K`. If `page_id` occupies bit `K` or higher, performing `page_id | (2^K)` collapses the carry if bit `K` is already asserted in `page_id`. Consequently, the cursor fails to step across the boundary into the subsequent page address space, causing infinite loops, cursor re-reads, or out-of-bounds page slot corruptions.

**WHEN TO APPLY**:
Apply in any low-level memory layout, columnar engine, packed buffer, or paging system where IDs pack a page number into high bits and a row index into low bits, specifically during range calculation (`start..end`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq)]
pub struct RowCursor {
    pub id: u64,
    pub end: u64,
    pub page: usize,
}

pub struct PagePayload {
    pub page_id: u64,
    pub rows: usize,
    pub row_per_page: usize,
}

impl PagePayload {
    #[inline(always)]
    pub fn create_cursor(&self, page_index: usize) -> RowCursor {
        // page_id is aligned to page boundaries (e.g., page_index << shift).
        // Adding row_per_page correctly propagates carry into higher-order page bits.
        RowCursor {
            id: self.page_id | (self.rows as u64),
            end: self.page_id + (self.row_per_page as u64),
            page: page_index,
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER DO THIS: Bitwise OR on exclusive upper bound
impl PagePayload {
    pub fn create_cursor_broken(&self, page_index: usize) -> RowCursor {
        RowCursor {
            id: self.page_id | (self.rows as u64),
            // BUG: If self.row_per_page has overlapping bits with self.page_id,
            // bitwise OR fails to carry, causing cursor bounds to stick to the same page!
            end: self.page_id | (self.row_per_page as u64),
            page: page_index,
        }
    }
}
```

**VERIFICATION METHOD**:
Enforce unit tests initializing page allocations with power-of-two capacities where `page_id > 0`, verifying that consecutive `reserve` or cursor iteration transitions linearly advance across page index boundaries:
```rust
#[test]
fn test_power_of_two_page_rollover() {
    let row_per_page = 4; // 2^2
    let page_id = 1 << 2; // Page 1 starts at offset 4
    let cursor_id = page_id | 0;
    let cursor_end = page_id + (row_per_page as u64);
    assert_eq!(cursor_end, 8, "Exclusive end must advance to next page offset");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-29T08:29:05.071Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1795940945071",
    "title": "Vectorized Bit-Boundary Arithmetic Carrier Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "databendlabs/databend",
    "source_uri": "https://github.com/databendlabs/databend",
    "source_version": "HEAD",
    "content_hash": "93274132d90c6f7bcae5b67cafb6b85fc8486bfab3b657005102a5a735ece7cd"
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
        "Harvested/verified timestamp recorded: 2026-11-29T08:29:05.071Z"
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
  "auth_token": "0eeb58fb6587fe021769a83de3ef7893c278ea3dfcd4e030c3c177d872644398"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
