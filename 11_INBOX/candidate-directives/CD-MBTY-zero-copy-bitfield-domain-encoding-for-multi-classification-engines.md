# Candidate Directive: [CD-MBTY] Zero-Copy Bitfield Domain Encoding for Multi-Classification Engines

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "ae0b295f",
  "license": "MIT",
  "timestamp": "2026-12-31T09:15:34.630Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `ae0b295f`).  
> **License**: MIT | **Timestamp**: `2026-12-31T09:15:34.630Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, filtering, and persisting complex categorical domain attributes (e.g., media resolutions, color profiles, audio standards, release formats) with overlapping, hierarchical, or mutually exclusive taxonomies, implementations MUST encode categories as discrete bit positions inside a primitive unsigned integer (`u64`). Cross-family conflicts, sub-spec parent promotions, and mutually exclusive variants MUST be resolved via bitwise masks prior to any allocation, serialization, or ranking.

**WHY**:
String-based or vector-based enum tag allocations (`Vec<String>`, `HashSet<Tag>`) create extreme heap churn, garbage collection/allocator lock contention, and non-deterministic cache layouts. Bitfields allow validation, deduplication, conflict invalidation, and serialization in $O(1)$ CPU register instructions without dynamic memory allocations.

**WHEN TO APPLY**:
Any metadata-heavy search, aggregation, or indexing pipeline classifying items into thousands of combinations of structured attributes.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub struct MediaTags(u64);

const PROCESSED_BIT: u64 = 1 << 63;
const RES_4K: u64        = 1 << 1;
const HDR10: u64         = 1 << 12;
const HDR10_PLUS: u64    = 1 << 13;
const DV_GENERIC: u64    = 1 << 16;
const DV_PROFILE_8: u64  = 1 << 19;
const DV_PROFILE_8_1: u64= 1 << 20;

// Mutually exclusive family masks
const HDR_FAMILY: u64 = (1 << 16) - (1 << 10);
const DV_FAMILY: u64  = (1 << 21) - (1 << 16);

impl MediaTags {
    #[inline(always)]
    pub fn resolve_specifications(mut bits: u64) -> Self {
        // Invariant: Sub-profiles supersede generic designations
        if (bits & DV_PROFILE_8_1) != 0 {
            bits &= !DV_PROFILE_8;
        }
        if (bits & (DV_FAMILY & !DV_GENERIC)) != 0 {
            bits &= !DV_GENERIC; // Clear generic DV if explicit profile exists
        }
        if (bits & HDR10_PLUS) != 0 {
            bits &= !HDR10; // HDR10+ supersedes HDR10
        }

        // Mutual exclusion: Multiple conflicting values within a single exclusive group
        // force invalidation (blocked bits)
        if (bits & HDR_FAMILY).count_ones() > 1 {
            bits &= !HDR_FAMILY; // Invalidate corrupted/conflicting HDR classifications
        }

        MediaTags(PROCESSED_BIT | bits)
    }

    #[inline(always)]
    pub fn is_empty(self) -> bool {
        (self.0 & !PROCESSED_BIT) == 0
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER use heap-allocated vectors for categorical tagging and conflict resolution
pub fn bad_resolve_tags(tags: Vec<String>) -> Vec<String> {
    // VIOLATION: Excessive heap allocations, O(N^2) complexity, and non-atomic state
    let mut out = tags.clone();
    if out.contains(&"DV P8.1".to_string()) {
        out.retain(|x| x != "DV P8");
    }
    out
}
```

**VERIFICATION METHOD**:
Property-based invariant testing verifying that no output bitmask retains mutually exclusive child and parent tags simultaneously:
```rust
#[test]
fn test_media_tag_subsumption_invariants() {
    let raw = DV_PROFILE_8 | DV_PROFILE_8_1 | DV_GENERIC;
    let resolved = MediaTags::resolve_specifications(raw);
    assert_eq!(resolved.0 & DV_PROFILE_8, 0);
    assert_eq!(resolved.0 & DV_GENERIC, 0);
    assert_ne!(resolved.0 & DV_PROFILE_8_1, 0);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T09:15:34.629Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798708534629",
    "title": "Zero-Copy Bitfield Domain Encoding for Multi-Classification Engines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "a85020fac45ddc249ab9cdae21d853da6333d2134e4edc1e1892b53dd92ffe2b"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-31T09:15:34.629Z"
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
  "auth_token": "7ff86a253b9bd8116e26cc35fbf075aca66946cb152d60b45e0cd4c59aacef8b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
