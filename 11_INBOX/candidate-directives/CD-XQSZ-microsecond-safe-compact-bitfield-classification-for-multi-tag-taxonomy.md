# Candidate Directive: [CD-XQSZ] Microsecond-Safe Compact Bitfield Classification for Multi-Tag Taxonomy

<!-- PROVENANCE_START
{
  "source_repository": "fish2018-pansou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T08:59:47.815Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fish2018-pansou-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fish2018-pansou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T08:59:47.815Z`  
> **Learning ID**: `LEARN-EVO-fish2018-pansou-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T08:59:48.082Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798880388082",
    "title": "Microsecond-Safe Compact Bitfield Classification for Multi-Tag Taxonomy",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fish2018-pansou-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "82a7796544f38234002523814921017500035ef5bddc5e2c5e6d70afca00efd2"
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
        "Harvested/verified timestamp recorded: 2027-01-02T08:59:48.082Z"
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
  "auth_token": "3372cc91388d3ac822123a9589c2bf0dce99ef3b255f5d5cfe58c6db1deb5203"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
