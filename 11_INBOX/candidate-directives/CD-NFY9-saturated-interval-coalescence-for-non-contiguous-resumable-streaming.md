# Candidate Directive: [CD-NFY9] Saturated Interval Coalescence for Non-Contiguous Resumable Streaming

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "bb4ddd93",
  "license": "AGPL-3.0",
  "timestamp": "2027-01-01T09:04:07.041Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `bb4ddd93`).  
> **License**: AGPL-3.0 | **Timestamp**: `2027-01-01T09:04:07.041Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Resumable chunk managers tracking sparse block completions MUST store ranges as an invariant-enforced collection of sorted, disjoint, and non-adjacent half-open intervals `[start, end)`. When inserting a new downloaded range `[offset, offset + len)`, the algorithm MUST use binary search partitioning (`partition_point`) to locate the overlapping or abutting slice in $O(\log N)$ time, expand the interval bounds to enclose intersecting ranges, and drain all subsumed intervals in a single contiguous mutation.

**WHY**:
Bitmaps where each bit represents a single chunk (e.g. 4 KiB) consume unconstrained memory when handling multi-gigabyte files (a 4 GB file requires 1 million bits / 128 KiB of flat memory, and tracking missing chunk slices introduces $O(N)$ scanning costs). An interval-coalesced slice uses minimal memory regardless of file size, remaining $O(1)$ when downloading sequentially, and prevents fragmentation bugs that cause duplicate downloads or missing end-of-file gaps.

**WHEN TO APPLY**:
Any network transfer engine, P2P client, block storage replication tool, or disk image flashing utility implementing resumable, out-of-order data transfers.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct ByteRange {
    pub start: u64,
    pub end: u64,
}

#[derive(Debug, Clone, Default)]
pub struct IntervalMap {
    total_size: u64,
    ranges: Vec<ByteRange>, // Invariant: sorted, disjoint, non-adjacent (ranges[i].end < ranges[i+1].start)
}

impl IntervalMap {
    pub fn new(total_size: u64) -> Self {
        Self { total_size, ranges: Vec::new() }
    }

    pub fn mark_range_done(&mut self, offset: u64, len: u64) {
        if len == 0 || offset >= self.total_size {
            return;
        }
        let end = offset.saturating_add(len).min(self.total_size);
        let mut new_range = ByteRange { start: offset, end };

        // 1. Locate the first range that ends >= new_range.start
        let pos = self.ranges.partition_point(|r| r.end < new_range.start);
        let mut merge_end = pos;

        // 2. Expand bounds across all overlapping or directly adjacent ranges
        while merge_end < self.ranges.len() && self.ranges[merge_end].start <= new_range.end {
            new_range.start = new_range.start.min(self.ranges[merge_end].start);
            new_range.end = new_range.end.max(self.ranges[merge_end].end);
            merge_end += 1;
        }

        // 3. Compact vector: replace first slot, drain the rest
        if pos == merge_end {
            self.ranges.insert(pos, new_range);
        } else {
            self.ranges[pos] = new_range;
            if merge_end > pos + 1 {
                self.ranges.drain(pos + 1..merge_end);
            }
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Vector of individual chunks or uncoalesced push
pub fn push_bad_chunk(ranges: &mut Vec<(u64, u64)>, offset: u64, len: u64) {
    // Leaks memory: vector grows linearly with chunk count (e.g. 100,000 items)
    // Produces overlapping and fragmented ranges that corrupt missing-gap planners.
    ranges.push((offset, offset + len));
}
```

**VERIFICATION METHOD**:
Implement property-based testing via `proptest`:
Generate arbitrary sequences of `(offset, len)` pairs bounded by `total_size`. After each mutation, assert:
1. `ranges.windows(2).all(|w| w[0].end < w[1].start)` (Disjoint & non-adjacent).
2. `ranges.iter().all(|r| r.start < r.end && r.end <= total_size)` (Well-formed boundaries).
3. Sum of range lengths equals the exact count of unique indices set in a reference bit-vector.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:07.040Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794247040",
    "title": "Saturated Interval Coalescence for Non-Contiguous Resumable Streaming",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "83e7e5fad3dbfd0aeee5fd02189aebcc72cc83659af9e0d082af7ed8204c8bbe"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:07.040Z"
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
  "auth_token": "94e1c86700811669cea326b2074b362e353827bb912df949f8eb688a9e14aab4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
