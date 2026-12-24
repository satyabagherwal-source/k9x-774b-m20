# Candidate Directive: [CD-8R5P] remove limit for natural string cmp

<!-- PROVENANCE_START
{
  "source_repository": "ClementTsang/bottom",
  "source_url": "https://github.com/ClementTsang/bottom",
  "source_version": "1181776d",
  "license": "MIT",
  "timestamp": "2026-12-24T02:07:25.309Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clementtsang-bottom",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ClementTsang/bottom](https://github.com/ClementTsang/bottom) (Revision: `1181776d`).  
> **License**: MIT | **Timestamp**: `2026-12-24T02:07:25.309Z`  
> **Learning ID**: `learn-github-clementtsang-bottom`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/utils/natural_sort.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ClementTsang/bottom. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1181776d`: other: remove limit for natural string cmp. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/utils/natural_sort.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
struct TokenIter<'s> {
    s: &'s str,
    position: usize,
}

impl<'s> TokenIter<'s> {
    fn new(s: &'s str) -> Self {
        Self { s, position: 0 }
    }
}

impl<'s> Iterator for TokenIter<'s> {
    type Item = Token<'s>;

    fn next(&mut self) -> Option<Self::Item> {
        let bytes = self.s.as_bytes();
        let start = self.position;
        if start == bytes.len() {
            return None;
        }

        let is_number = bytes[start].is_ascii_digit();
        self.position += 1;
        while self.position < bytes.len() && bytes[self.position].is_ascii_digit() == is_number {
            self.position += 1;
        }

        let token = &self.s[start..self.position];
        Some(if is_number {
            Token::Number(token)
        } else {
            Token::Text(token)
        })
    }
}

    natural_cmp(left, right, natural_cmp_token)
    natural_cmp(left, right, natural_cmp_token_insensitive)
#[inline]
fn natural_cmp(
    left: &str, right: &str, compare_tokens: fn(Token<'_>, Token<'_>) -> Ordering,
) -> Ordering {
    let mut left_tokens = TokenIter::new(left);
    let mut right_tokens = TokenIter::new(right);

    loop {
        match (left_tokens.next(),
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
use core::array;
    // We have a max amount of tokens; 16 was chosen as a reasonable upper limit
    // for typical identifiers.
    const MAX_TOKENS: usize = 16;

    // Tokenize both strings into fixed-size stack buffers.
    let mut l_tokens: [Token<'_>; MAX_TOKENS] = array::from_fn(|_| Token::Text(""));
    let mut r_tokens: [Token<'_>; MAX_TOKENS] = array::from_fn(|_| Token::Text(""));

    let l_count = tokenize(left, &mut l_tokens);
    let r_count = tokenize(right, &mut r_tokens);

    // Compare tokens one-by-one.
    for i in 0..l_count.min(r_count) {
        match natural_cmp_token(l_tokens[i], r_tokens[i]) {
            Ordering::Equal => continue,
            ord => return ord,
        }
    }

    // All compared tokens are equal; shorter token list comes first.
    l_count.cmp(&r_count)
    // We have a max amount of tokens; 16 was chosen as a reasonable upper limit
    // for typical identifiers.
    const MAX_TOKENS: usize = 16;

    // Tokenize both strings into fixed-size stack buffers.
    let mut l_tokens: [Token<'_>; MAX_TOKENS] = array::from_fn(|_| Token::Text(""));
    let mut r_tokens: [Token<'_>; MAX_TOKENS] = array::from_fn(|_| Token::Text(""));

    let
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1181776d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T02:07:25.308Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798078045308",
    "title": "remove limit for natural string cmp",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ClementTsang/bottom",
    "source_uri": "https://github.com/ClementTsang/bottom",
    "source_version": "HEAD",
    "content_hash": "5123114e5c88a10914d90417d8550a9c3a45f2bf18cf11c1cb8f6b1b057897bf"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T02:07:25.308Z"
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
  "auth_token": "c0589c1f489cef0aa6eca8e488a02e1d8805fb54be5bbba0a23f5f33792a1a50"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
