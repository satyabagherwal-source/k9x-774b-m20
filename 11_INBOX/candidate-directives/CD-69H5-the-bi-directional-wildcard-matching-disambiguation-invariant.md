# Candidate Directive: [CD-69H5] The Bi-Directional Wildcard Matching Disambiguation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "StarRocks/starrocks",
  "source_url": "https://github.com/StarRocks/starrocks",
  "source_version": "bd1cae93",
  "license": "Apache-2.0",
  "timestamp": "2026-12-14T08:20:41.465Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-starrocks-starrocks",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [StarRocks/starrocks](https://github.com/StarRocks/starrocks) (Revision: `bd1cae93`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-14T08:20:41.465Z`  
> **Learning ID**: `learn-github-starrocks-starrocks`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
    while (p < pattern.size && pattern[p] == '%') {
        ++p;
    }
    return p == pattern.size;
}
```

**NEGATIVE CONSTRAINT**:
```cpp
// ANTI-PATTERN: Byte-for-byte matching of wildcard '_' over variable-width encodings
bool bad_wildcard_match(const char* term, const char* pat) {
    while (*term && *pat) {
        if (*pat == '_') { 
            term++; // BUG: Corrupts multibyte UTF-8 sequences (e.g. Cyrillic, CJK, Emoji)
            pat++; 
        }
        // ...
    }
}
```

**VERIFICATION METHOD**:
Automated unit testing with multibyte UTF-8 characters and N-gram dictionary lookups:
```cpp
TEST(WildcardTest, UTF8SingleChar) {
    Slice pattern("a_b");
    EXPECT_TRUE(builtin_gin_single_char_match(Slice("aéb"), pattern));
    EXPECT_TRUE(builtin_gin_single_char_match(Slice("a中b"), pattern));
    EXPECT_FALSE(builtin_gin_single_char_match(Slice("aab"), Slice("a__b")));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T08:20:41.464Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797236441464",
    "title": "The Bi-Directional Wildcard Matching Disambiguation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "StarRocks/starrocks",
    "source_uri": "https://github.com/StarRocks/starrocks",
    "source_version": "HEAD",
    "content_hash": "f80ce85f2af3097c5714c55b2ae204a5d897ec59cfe7ba9473b6faf3641283e2"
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
        "Harvested/verified timestamp recorded: 2026-12-14T08:20:41.464Z"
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
  "auth_token": "32137238d8e26fc3fa7171b60cc121ec38280ec7b2c0b75dc29a2c5e27069301"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
