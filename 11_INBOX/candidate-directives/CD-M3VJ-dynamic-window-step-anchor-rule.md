# Candidate Directive: [CD-M3VJ] Dynamic Window Step Anchor Rule

<!-- PROVENANCE_START
{
  "source_repository": "xerj-org-xerj-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:58.350Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-xerj-org-xerj-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xerj-org-xerj-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:58.350Z`  
> **Learning ID**: `LEARN-EVO-xerj-org-xerj-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:58.495Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459518495",
    "title": "Dynamic Window Step Anchor Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xerj-org-xerj-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "271a164e29eca4665e988560c27e8059e4d0d87c1e9ec2901b9bf606ea39182e"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:58.495Z"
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
  "auth_token": "120290ab279bc1d28b7c24e895f912da9556c80cbd4f34346220297f972c3ef2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
