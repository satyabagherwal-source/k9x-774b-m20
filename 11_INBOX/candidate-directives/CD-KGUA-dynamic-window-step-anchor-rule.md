# Candidate Directive: [CD-KGUA] Dynamic Window Step Anchor Rule

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org/xerj",
  "source_url": "https://github.com/xerj-org/xerj",
  "source_version": "6dc137b1",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T08:30:41.986Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xerj-org-xerj",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org/xerj](https://github.com/xerj-org/xerj) (Revision: `6dc137b1`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T08:30:41.986Z`  
> **Learning ID**: `learn-github-xerj-org-xerj`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When sliding a window across continuous sequences using variable-length chunking (e.g., breaking at sentence or word delimiters), the next window's start position MUST be computed relative to the **actual chosen break boundary**, NOT relative to the current window's theoretical start offset. Furthermore, the calculated start position MUST be strictly clamped to `max(current_start + 1)` to prevent infinite zero-step loops.

**WHY**:
Advancing a sliding window by a constant step derived from nominal window capacity (`start = current_start + (chunk_size - overlap)`) when an early boundary is chosen causes silent sequence truncation. The data between the early break boundary and the theoretical start point is dropped from subsequent windows. If the overlap is larger than the actual chunk length, advancing without `max(current_start + 1)` will regress or halt the cursor, triggering an infinite processing loop.

**WHEN TO APPLY**:
Any text-chunking engine, tokenizer, streaming audio segmenter, batch sliding-window log processor, or binary packet frame slicer where splits prefer logical semantic delimiters over raw offsets.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn chunk_stream(text: &str, chunk_size: usize, overlap: usize) -> Vec<(usize, usize)> {
    assert!(overlap < chunk_size, "overlap must be smaller than chunk_size");
    if text.is_empty() {
        return Vec::new();
    }

    let chars: Vec<(usize, char)> = text.char_indices().collect();
    let char_count = chars.len();
    let mut chunks = Vec::new();
    let mut chunk_start_char = 0usize;

    while chunk_start_char < char_count {
        let chunk_end_char = (chunk_start_char + chunk_size).min(char_count);

        // Resolve logical boundary (fallback to physical end)
        let break_char = if chunk_end_char >= char_count {
            char_count
        } else {
            find_logical_boundary(&chars, chunk_start_char, chunk_end_char)
                .unwrap_or(chunk_end_char)
        };

        let byte_start = chars[chunk_start_char].0;
        let byte_end = if break_char >= char_count {
            text.len()
        } else {
            chars[break_char].0
        };

        chunks.push((byte_start, byte_end));

        if break_char >= char_count {
            break;
        }

        // CRITICAL INVARIANT: Anchor next start to break_char, clamped to ensure forward motion.
        chunk_start_char = break_char
            .saturating_sub(overlap)
            .max(chunk_start_char + 1);
    }
    chunks
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Fixed-step progression from chunk_start_char.
// If break_char occurs at chunk_start_char + 100, and chunk_size - overlap == 448,
// then indices (chunk_start_char + 100)..(chunk_start_char + 448) are permanently DROPPED.
let step = chunk_size - overlap;
while chunk_start_char < char_count {
    let break_char = find_logical_boundary(&chars, chunk_start_char, chunk_start_char + chunk_size)
        .unwrap_or(chunk_start_char + chunk_size);
    emit(&text[chunk_start_char..break_char]);
    chunk_start_char += step; // DEFECT: Skips data or enters backward step when break is early!
}
```

**VERIFICATION METHOD**:
Implement a byte-coverage assertion across test inputs:
```rust
#[test]
fn verify_sliding_window_zero_gap_invariant() {
    let input = "Sentence 1. Sentence 2 is quite long. Sentence 3. End.";
    let chunks = chunk_stream(input, 20, 5);
    let mut covered = vec![false; input.len()];
    for (start, end) in chunks {
        for b in &mut covered[start..end] {
            *b = true;
        }
    }
    for (i, &is_covered) in covered.iter().enumerate() {
        let ch = input.as_bytes()[i] as char;
        if !ch.is_whitespace() {
            assert!(is_covered, "Byte index {i} ('{ch}') dropped by chunker!");
        }
    }
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:30:41.984Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459441984",
    "title": "Dynamic Window Step Anchor Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xerj-org/xerj",
    "source_uri": "https://github.com/xerj-org/xerj",
    "source_version": "HEAD",
    "content_hash": "ac7555d221b6d907db8fa450070d69b0abdcf2ff94c8bd28582117610d963f9b"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:30:41.985Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d3cea6edee958d2a4503cd3eb6164d0f706ef18a2d2498a6d94f37575ec4793d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
