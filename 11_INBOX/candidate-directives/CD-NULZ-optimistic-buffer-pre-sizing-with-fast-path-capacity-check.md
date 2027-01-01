# Candidate Directive: [CD-NULZ] Optimistic Buffer Pre-sizing with Fast-Path Capacity Check

<!-- PROVENANCE_START
{
  "source_repository": "vcaesar/riot",
  "source_url": "https://github.com/vcaesar/riot",
  "source_version": "06dc7790",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:26.039Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vcaesar-riot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vcaesar/riot](https://github.com/vcaesar/riot) (Revision: `06dc7790`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:26.039Z`  
> **Learning ID**: `learn-github-vcaesar-riot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When building or transforming variable-length UTF-8 token buffers, code MUST preallocate an optimistic byte slice sized to `len(input_runes) * utf8.UTFMax`, attempt non-allocating writes within the allocated capacity, and MUST ONLY allocate a fallback slice when the predicted byte length exceeds the current slice boundary.

**WHY**:
In search indexing engines, tokenizers process millions of terms per second. Reallocating strings or relying on `append()` induces GC overhead and pointer chasing. An optimistic slice allocation matching the maximum theoretical byte width ($N \times 4$) allows zero-heap-reallocation encoding during the tight loop.

**WHEN TO APPLY**:
Text analysis pipelines, token stemmers, custom UTF-8 parsers, and binary serialization loops where output size is bounded by a scalar multiple of input length.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package analysis

import "unicode/utf8"

// BuildTermFromRunesOptimistic encodes runes into an existing buffer without
// reallocating unless capacity is strictly exceeded.
func BuildTermFromRunesOptimistic(buf []byte, runes []rune) []byte {
	rv := buf
	used := 0
	for _, r := range runes {
		nextLen := utf8.RuneLen(r)
		if nextLen < 0 {
			// Skip invalid UTF-8 replacement
			continue
		}
		if used+nextLen > len(rv) {
			// Grow conservatively to upper bound: remaining runes * utf8.UTFMax
			newBuf := make([]byte, used+(len(runes)*utf8.UTFMax))
			copy(newBuf, rv[:used])
			rv = newBuf
		}
		written := utf8.EncodeRune(rv[used:], r)
		used += written
	}
	return rv[:used]
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Induces multiple slice re-allocations and heap escapes
func BuildTermFromRunesNaive(runes []rune) []byte {
	var out []byte
	for _, r := range runes {
		buf := make([]byte, utf8.UTFMax)
		n := utf8.EncodeRune(buf, r)
		out = append(out, buf[:n]...) // Escapes to heap; continuous reallocation
	}
	return out
}
```

**VERIFICATION METHOD**:
Run `go test -bench=. -benchmem` asserting that `Allocations/op` is exactly 0 when passing a pre-allocated scratch buffer to `BuildTermFromRunesOptimistic`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:26.037Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794266037",
    "title": "Optimistic Buffer Pre-sizing with Fast-Path Capacity Check",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vcaesar/riot",
    "source_uri": "https://github.com/vcaesar/riot",
    "source_version": "HEAD",
    "content_hash": "d3ea17f291f52811a488d95ff8faa52886e8806164045757d3b8fe94ed45d3f0"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:26.037Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "d3a8aa12de3c307567661d61da3fbad26de7016b7b1ba4486c54b6fb173cc8fa"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
