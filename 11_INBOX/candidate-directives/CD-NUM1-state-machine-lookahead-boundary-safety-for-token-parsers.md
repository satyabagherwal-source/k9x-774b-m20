# Candidate Directive: [CD-NUM1] State-Machine Lookahead Boundary Safety for Token Parsers

<!-- PROVENANCE_START
{
  "source_repository": "vcaesar/riot",
  "source_url": "https://github.com/vcaesar/riot",
  "source_version": "06dc7790",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T09:04:26.041Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vcaesar-riot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vcaesar/riot](https://github.com/vcaesar/riot) (Revision: `06dc7790`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T09:04:26.041Z`  
> **Learning ID**: `learn-github-vcaesar-riot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Token parsing state machines evaluating lookahead runes (peeking) MUST explicitly guard against nil pointer dereferencing when evaluating `peek *rune`, AND MUST NOT advance internal collection state (`startedCollecting = true`) on reject conditions or invalid transitions.

**WHY**:
Lexical analyzers encountering trailing runes at end-of-stream receive `peek == nil`. Dereferencing `*peek` without guard assertions crashes the indexing engine with a SIGSEGV runtime panic, bringing down the indexing process.

**WHEN TO APPLY**:
All lexical scanners, camel-case splitters, grammar tokenizers, and language-specific word segmenters.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
package token

import "unicode"

type UpperCaseState struct {
	startedCollecting bool
	collectingUpper   bool
}

func (s *UpperCaseState) Member(sym rune, peek *rune) bool {
	// Guard 1: Must be a valid unicode letter
	if !unicode.IsLower(sym) && !unicode.IsUpper(sym) {
		return false
	}

	// Guard 2: Lookahead boundary check. If peek is nil, we are at EOF/Tape End.
	// CamelCase transition check: "A" followed by "b" belongs to the next token.
	if peek != nil && unicode.IsUpper(sym) && unicode.IsLower(*peek) {
		return false
	}

	if !s.startedCollecting {
		s.startedCollecting = true
		s.collectingUpper = unicode.IsUpper(sym)
		return true
	}

	return s.collectingUpper == unicode.IsUpper(sym)
}
```

**NEGATIVE CONSTRAINT**:
```go
// ANTI-PATTERN: Blind dereference of lookahead pointer
func (s *UpperCaseState) MemberUnsafe(sym rune, peek *rune) bool {
	// PANIC: If peek is nil (end of tape), *peek triggers runtime nil pointer panic
	if unicode.IsUpper(sym) && unicode.IsLower(*peek) {
		return false
	}
	return true
}
```

**VERIFICATION METHOD**:
Execute property-based fuzz tests feeding zero-length, single-character, and boundary-overflow UTF-8 sequences to tokenizer state classes:
```go
func FuzzTokenizerState(f *testing.F) {
	f.Add([]byte("A"))
	f.Add([]byte(""))
	f.Fuzz(func(t *testing.T, data []byte) {
		state := &UpperCaseState{}
		runes := []rune(string(data))
		for i := 0; i < len(runes); i++ {
			var peek *rune
			if i+1 < len(runes) {
				peek = &runes[i+1]
			}
			_ = state.Member(runes[i], peek)
		}
	})
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:04:26.040Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794266040",
    "title": "State-Machine Lookahead Boundary Safety for Token Parsers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vcaesar/riot",
    "source_uri": "https://github.com/vcaesar/riot",
    "source_version": "HEAD",
    "content_hash": "7f34bd06305dfe84a578d8c6695f1d58d9dd324a33a990a38c649c4fb4ee41a3"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:04:26.040Z"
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
  "auth_token": "7c8b6f1566b828287024763e20d43009e9f8ed6a49fd4f7ac6bfbb618c92b541"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
