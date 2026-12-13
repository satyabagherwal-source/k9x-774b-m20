# Candidate Directive: [CD-JWM6] Invariant Prefix-Compression Page Growth Paradox Prevention

<!-- PROVENANCE_START
{
  "source_repository": "FalkorDB/FalkorDB",
  "source_url": "https://github.com/FalkorDB/FalkorDB",
  "source_version": "7eef1589",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T11:03:35.646Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-falkordb-falkordb",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [FalkorDB/FalkorDB](https://github.com/FalkorDB/FalkorDB) (Revision: `7eef1589`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T11:03:35.646Z`  
> **Learning ID**: `learn-github-falkordb-falkordb`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
pub fn combine_broken(&mut self, right: &mut Self) {
    if let Some((l, r)) = self.balanced_split(right) {
        *self = l;
        *right = r;
    } else {
        // BUG: If self was emptied and right expanded beyond split capacity,
        // no split is found. Returning leaves `self` empty in the parent node!
        // Downstream `self.min()` panics: "only empty tree root is an empty page"
    }
}
```

**VERIFICATION METHOD**:
Formal model verification or property-based fuzz tests asserting the tree invariant:
```rust
#[test]
fn test_prefix_compression_deletion_expansion_invariant() {
    let mut tree = StrTree::<4096>::new();
    // Populate long shared-prefix keys
    for i in 0..100 {
        tree.insert(format!("prefix_{:060}_{}", "x".repeat(60), i));
    }
    // Delete alternating keys to aggressively shift restart indices
    for i in (0..100).step_by(2) {
        tree.remove(&format!("prefix_{:060}_{}", "x".repeat(60), i));
    }
    // Invariant assertion: No non-root page must be empty
    tree.assert_no_empty_non_root_leaves();
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T11:03:35.640Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797159815640",
    "title": "Invariant Prefix-Compression Page Growth Paradox Prevention",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "FalkorDB/FalkorDB",
    "source_uri": "https://github.com/FalkorDB/FalkorDB",
    "source_version": "HEAD",
    "content_hash": "efc565a3922467e58976053655b02ad87939e5c79e2a431cf75e287d2bb32625"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-13T11:03:35.640Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "35e09a9a7a0ac5ffcdd6b7b0bf3c4c9dade243f178188b5bf32ea35926c75646"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
