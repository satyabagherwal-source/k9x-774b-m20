# Candidate Directive: [CD-2S9U] Disjoint Union Bitmap for Network Byte-Range Resumability

<!-- PROVENANCE_START
{
  "source_repository": "beautifulrem/tdl-next",
  "source_url": "https://github.com/beautifulrem/tdl-next",
  "source_version": "561a0d32",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T08:44:42.786Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-beautifulrem-tdl-next",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [beautifulrem/tdl-next](https://github.com/beautifulrem/tdl-next) (Revision: `561a0d32`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T08:44:42.786Z`  
> **Learning ID**: `learn-github-beautifulrem-tdl-next`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:  
State-tracking for resumable binary downloads over non-transactional or chunked protocols MUST be modeled as a strictly ordered, disjoint, non-adjacent set of half-open intervals `[start, end)`. Any missing range calculation MUST dynamically align request segments to server protocol boundaries (e.g., 4096-byte standard or 1024-byte precise chunks) while enforcing an absolute bounded execution ceiling (`MAX_PLANNED_CHUNKS`) to prevent memory starvation from fragmented state.

**WHY**:  
Bitmaps using 1-bit per chunk allocate linear memory proportional to file size, causing massive overhead on multi-gigabyte files (e.g., a 2GB file with 1KB chunks requires 2M bits). Simple counters fail on out-of-order multi-connection downloads. Failure to align chunk request ranges to provider-mandated byte boundaries causes MTProto to reject calls with protocol exceptions (`LIMIT_INVALID`, `OFFSET_INVALID`).

**WHEN TO APPLY**:  
In all multi-threaded, multiplexed, or resumed file downloaders (Telegram, S3 multipart, BitTorrent, HTTP range streams).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[derive(Debug, Clone, Copy, PartialEq, Eq, PartialOrd, Ord)]
pub struct ByteRange {
    pub start: u64,
    pub end: u64, // Half-open [start, end)
}

#[derive(Debug, Clone, Default)]
pub struct ChunkBitmap {
    total_size: u64,
    ranges: Vec<ByteRange>, // Invariant: Sorted, disjoint, non-adjacent
}

impl ChunkBitmap {
    pub fn mark_range_done(&mut self, offset: u64, len: u64) {
        if len == 0 || offset >= self.total_size {
            return;
        }
        let mut new_range = ByteRange {
            start: offset,
            end: offset.saturating_add(len).min(self.total_size),
        };
        
        let pos = self.ranges.partition_point(|r| r.end < new_range.start);
        let mut merge_end = pos;
        while merge_end < self.ranges.len() && self.ranges[merge_end].start <= new_range.end {
            new_range.start = new_range.start.min(self.ranges[merge_end].start);
            new_range.end = new_range.end.max(self.ranges[merge_end].end);
            merge_end += 1;
        }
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
// ANTI-PATTERN: Using a dense boolean vector for chunk tracking.
// For a 64 GB transfer, this consumes 16+ MB of heap per task,
// suffers cache misses, and cannot be serialized cheaply to an ACID transaction.
pub struct BadChunkTracker {
    chunks: Vec<bool>, // Heap bloat and slow gap reconciliation
}
```

**VERIFICATION METHOD**:
Property-based testing via `proptest`: Generate arbitrary sequences of overlapping, adjacent, and discrete `(offset, length)` writes. Assert that at all times:
1. `ranges` is strictly sorted: `r[i].end < r[i+1].start`.
2. Total completed bytes equals sum of range lengths.
3. Compact binary roundtrip (`to_compact_bytes` / `from_compact_bytes`) is lossless.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:44:42.785Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620282785",
    "title": "Disjoint Union Bitmap for Network Byte-Range Resumability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "beautifulrem/tdl-next",
    "source_uri": "https://github.com/beautifulrem/tdl-next",
    "source_version": "HEAD",
    "content_hash": "00d3334332a418e61e5b9d2ef8f6b5b53da7437433aef54033dc52a90155cbc4"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:44:42.785Z"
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
  "auth_token": "c127cf52dca915ae36b1a1b7167811628f1b2c70cb8c54e6c6907659e40fed72"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
