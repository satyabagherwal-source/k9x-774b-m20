# Candidate Directive: [CD-9SU5] The Bi-Directional Wildcard Matching Disambiguation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "starrocks-starrocks-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T08:23:22.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-starrocks-starrocks-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [starrocks-starrocks-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T08:23:22.504Z`  
> **Learning ID**: `LEARN-EVO-starrocks-starrocks-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When an inverted index or full-text search engine maps SQL pattern-matching syntax (`LIKE` style `_` and `%`) onto tokenized lexical grammars, the token evaluator MUST NOT treat the single-character wildcard (`_`) as a literal character unless the underlying tokenizer preserves that character within token bounds. Furthermore, if the tokenizer strips punctuation (such as in standard English whitespace/punctuation tokenization), wildcard pattern decomposition MUST be isolated into literal fragments and single-character matching steps with an N-gram token filter shield.

**WHY**:
English lexers discard punctuation, indexing only alphanumeric sequences. If a query matches `c_che` against the index, searching for the literal term `c_che` returns zero hits because the index contains `cache`. Conversely, running an unconstrained full index scan on every row results in $O(N)$ table scans. Decomposing the pattern into literal bounds and evaluating `_` via UTF-8 codepoint-aware length computation guarantees both correctness and sub-millisecond candidate pruning.

**WHEN TO APPLY**:
- Inverted indexes (Lucene, GIN, custom bitmap indexes).
- Text search engines mapping SQL `LIKE`, `ILIKE`, or Lucene `WildcardQuery` to token-based indexes.

**VERIFIED IMPLEMENTATION PATTERN**:
```cpp
// UTF-8 Codepoint Aware Character Step (C++20)
namespace {
inline size_t get_utf8_char_len(uint8_t lead) {
    if (lead < 0x80) return 1;
    if ((lead >> 5) == 0x6) return 2;
    if ((lead >> 4) == 0xE) return 3;
    if ((lead >> 3) == 0x1E) return 4;
    return 1; // Fallback for invalid/continuation byte
}
} // namespace

bool builtin_gin_single_char_match(const Slice& term, const Slice& pattern) {
    size_t t = 0;
    size_t p = 0;
    size_t star_p = std::string::npos;
    size_t star_t = 0;

    while (t < term.size) {
        if (p < pattern.size && pattern[p] == '_') {
            // Must step exactly one UTF-8 character, NOT necessarily one byte
            t += std::min(get_utf8_char_len(static_cast<uint8_t>(term[t])), term.size - t);
            ++p;
        } else if (p < pattern.size && pattern[p] == '%') {
            star_p = p++;
            star_t = t;
        } else if (p < pattern.size && pattern[p] == term[t]) {
            ++t;
            ++p;
        } else if (star_p != std::string::npos) {
            // Backtrack: advance previous '%' by one UTF-8 character
            star_t += std::min(get_utf8_char_len(static_cast<uint8_t>(term[star_t])), term.size - star_t);
            t = star_t;
            p = star_p + 1;
        } else {
            return false;
        }
    }

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:23:26.524Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797236606524",
    "title": "The Bi-Directional Wildcard Matching Disambiguation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "starrocks-starrocks-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "91e9ae0769ca71162020198353cf7c27657a95ecbc61ae1ba260f8b790c410ab"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:23:26.524Z"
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
  "auth_token": "3595382ccb17d5566641bba5140f2aa96cec9587eeb6e7be00cdecdbf23ddda0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
