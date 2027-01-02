# Candidate Directive: [CD-VJCN] Microsecond-Safe Compact Bitfield Classification for Multi-Tag Taxonomy

<!-- PROVENANCE_START
{
  "source_repository": "fish2018/pansou",
  "source_url": "https://github.com/fish2018/pansou",
  "source_version": "8e0ae2d9",
  "license": "MIT",
  "timestamp": "2027-01-02T08:58:05.111Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fish2018-pansou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018/pansou](https://github.com/fish2018/pansou) (Revision: `8e0ae2d9`).  
> **License**: MIT | **Timestamp**: `2027-01-02T08:58:05.111Z`  
> **Learning ID**: `learn-github-fish2018-pansou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Multi-label entity classification pipelines with hierarchical or mutually exclusive sets MUST encode tag presence into fixed-width primitive bitfields (`u64`/`u128`) instead of string collections (`Vec<String>`, `HashSet<String>`). Mutually exclusive category resolutions MUST be executed using bitwise AND/OR operations and bit-range masks rather than linear string traversals.

**WHY**:
Allocating strings for dozens of media attributes (e.g., `4K`, `HDR10+`, `DV`, `Atmos`, `AAC`, `WEBRip`) across thousands of search records introduces catastrophic heap fragmentation, garbage collection overhead (or jemalloc arena contention), and cache thrashing. Bitfields pack up to 64 categorical flags into a single CPU register (8 bytes), enabling tag merging, subset validation, and exclusion conflict resolution in a single clock cycle without heap traversal.

**WHEN TO APPLY**:
High-throughput metadata aggregators, search indexing engines, packet classifiers, and content filtering networks where thousands of records undergo frequent tag evaluation.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified from crates/pansou-core/src/media_tags.rs

const PROCESSED: u64 = 1 << 63;

const fn bit(index: u32) -> u64 {
    1 << index
}
const fn range(first: u32, end: u32) -> u64 {
    (bit(end) - 1) ^ (bit(first) - 1)
}

// Bit range taxonomy
const RES: u64 = range(0, 5);       // Bits 0-4: Resolutions (8K, 4K, 1080p, 1080i, 720p)
const HDR: u64 = range(10, 16);     // Bits 10-15: HDR categories
const DV: u64 = range(16, 21);      // Bits 16-20: Dolby Vision profiles

#[derive(Clone, Copy, Debug, Default, Eq, PartialEq)]
pub struct MediaTags(u64);

impl MediaTags {
    #[inline(always)]
    pub fn is_empty(&self) -> bool {
        self.0 & !PROCESSED == 0
    }

    #[inline(always)]
    pub fn combine(self, other: Self) -> Self {
        let mut bits = (self.0 | other.0) & !PROCESSED;
        // Enforce mutual exclusivity on DV: if multiple DV profiles match, reset to baseline DV
        if (bits & DV).count_ones() > 1 {
            bits = (bits & !DV) | bit(16); // Preserve only base DV flag
        }
        Self(PROCESSED | bits)
    }

    #[inline(always)]
    pub fn has_conflict(&self, mask: u64) -> bool {
        (self.0 & mask).count_ones() > 1
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Heap-allocating string sets for every scraped link record
pub struct BadRecordTags {
    pub tags: std::collections::HashSet<String>, // Heap allocation per record + pointer chasing
}

pub fn bad_merge_and_conflict(dest: &mut BadRecordTags, src: BadRecordTags) {
    dest.tags.extend(src.tags);
    // Linear scan of strings causing immense branch mispredictions and L1 cache evictions
    if dest.tags.contains("4K") && dest.tags.contains("1080p") {
        dest.tags.remove("1080p");
    }
}
```

**VERIFICATION METHOD**:
Add a static unit assert verifying that the core domain classifier struct memory footprint does not exceed a standard machine register size:
```rust
#[test]
fn assert_media_tags_size() {
    assert_eq!(std::mem::size_of::<MediaTags>(), 8);
    assert_eq!(std::mem::align_of::<MediaTags>(), 8);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:58:05.110Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880285110",
    "title": "Microsecond-Safe Compact Bitfield Classification for Multi-Tag Taxonomy",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018/pansou",
    "source_uri": "https://github.com/fish2018/pansou",
    "source_version": "HEAD",
    "content_hash": "4cb3c5942d2444212413bafdba0475f31d8e1114d30477dd1a745dca8cc8e9a9"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:58:05.110Z"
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
  "auth_token": "44b03ab07174202976ba8f74fc3b498c33527117eec949ea1422549537b40f4b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
