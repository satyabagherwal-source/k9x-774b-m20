# Candidate Directive: [CD-P17Z] Saturated Interval Coalescence for Non-Contiguous Resumable Streaming

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem-tdl-next-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:05:21.016Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-beautifulrem-tdl-next-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem-tdl-next-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:05:21.016Z`  
> **Learning ID**: `LEARN-EVO-beautifulrem-tdl-next-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:05:21.262Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794321262",
    "title": "Saturated Interval Coalescence for Non-Contiguous Resumable Streaming",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem-tdl-next-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "4d68d2a5407f70626e369caba37909ba7ae24eb34b20ac9fbeaf4e5e519be7d0"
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:05:21.262Z"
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
  "auth_token": "ed32f4c22298eff224d11334e2f842228d3c15eebf2395dac28b9b54a2dc18cd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
