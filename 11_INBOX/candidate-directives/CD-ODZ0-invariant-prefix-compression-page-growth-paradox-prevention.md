# Candidate Directive: [CD-ODZ0] Invariant Prefix-Compression Page Growth Paradox Prevention

<!-- PROVENANCE_START
{
  "source_repository": "falkordb-falkordb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T11:07:04.601Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-falkordb-falkordb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [falkordb-falkordb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T11:07:04.601Z`  
> **Learning ID**: `LEARN-EVO-falkordb-falkordb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Data structures using delta/prefix compression (such as suffix-encoded B-Tree leaves) MUST NOT assume that key deletion monotonically reduces or preserves serialized page size. The balance/split/merge logic MUST evaluate page re-encoding size during deletion, and MUST provide an overflow-spill fallback before attempting leaf merges or invoking minimum-bound extractors (`min()`).

**WHY**:
In prefix-compressed pages with periodic key restarts (e.g., storing a full key every $K$ entries, with intervening keys stored as prefix-length + suffix), deleting a full restart key or its preceding sibling forces the subsequent suffix-compressed key to promote to a full-length uncompressed restart key. If adjacent keys contain long repetitive prefixes, promoting a suffix to a full key increases the page's byte footprint (e.g., a 4050-byte page expanding to 5897 bytes following 13 key deletions). If an empty sibling leaf attempts a `combine` with this now-oversized neighbor, splitting fails to find a partition fitting two physical page bounds (e.g., 4096 bytes). Leaving the empty leaf in the tree causes immediate panics on range scans or index seeks invoking `leaf.min()`.

**WHEN TO APPLY**:
Apply to any disk- or page-backed indexed data structure (B-Trees, SSTables, LSM blocks, trie-leaves) employing prefix truncation, dictionary deduplication, or frame-of-reference (FoR) compression on variable-length keys.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Safe invariant for prefix-compressed page merges
impl StrLeaf {
    pub fn combine(&mut self, right: &mut Self, max_page_size: usize) -> CombineResult {
        // Invariant Guard: Handle fully drained leaves prior to attempting balanced splits
        if self.is_empty() {
            if right.is_empty() {
                return CombineResult::Drained;
            }
            std::mem::swap(self, right);
            return CombineResult::MergedIntoLeft;
        }
        if right.is_empty() {
            return CombineResult::MergedIntoLeft;
        }

        // Measure serialized size after key removals moved restart points
        let encoded_total_size = self.projected_merged_size(right);
        
        if encoded_total_size <= max_page_size {
            self.absorb_all(right);
            CombineResult::MergedIntoLeft
        } else if let Some((left_split, right_split)) = self.find_balanced_split(right, max_page_size) {
            *self = left_split;
            *right = right_split;
            CombineResult::Rebalanced
        } else {
            // FALLBACK SPILL: Re-encoding expanded beyond physical limits.
            // Allocate a spill page and distribute keys rather than leaving
            // an empty leaf or returning unchanged pairs that violate tree invariants.
            CombineResult::RequiresSpill(self.split_into_three_way(right, max_page_size))
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Assuming key deletion guarantees fit, panicking on empty min()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:07:04.764Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797160024764",
    "title": "Invariant Prefix-Compression Page Growth Paradox Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "falkordb-falkordb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "81b7a60909eeb7f7a3416bc04e37c439d789bd65767d6a67fa681d5b2ffdd209"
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:07:04.764Z"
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
  "auth_token": "9cea1f589b7fda5ec982d9475ddd51d2881559f7c5038b244d9742e4a0574ce4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
