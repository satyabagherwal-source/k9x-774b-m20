# Candidate Directive: [CD-WOND] Longest-Prefix/Suffix Dominance in Associative Path Maps

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp/bat",
  "source_url": "https://github.com/sharkdp/bat",
  "source_version": "b6818f5a",
  "license": "Apache-2.0",
  "timestamp": "2026-12-16T08:16:35.017Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-sharkdp-bat",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp/bat](https://github.com/sharkdp/bat) (Revision: `b6818f5a`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-16T08:16:35.017Z`  
> **Learning ID**: `learn-github-sharkdp-bat`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When matching and stripping configurable string tokens, extensions, or ignored suffixes from file paths, identifiers, or URLs, the resolver **MUST NOT** exit on the first match found in an arbitrary traversal. The lookup engine **MUST** compute the maximal match length across the entire candidate set (greedy longest-match invariant) to prevent shorter generic default tokens from shadowing more specific, longer user-configured tokens.

**WHY**:
If default suffixes contain `.bak` and a user registers `.custom.bak`, iteration order in an unordered set or early-return list traversal causes `file.rs.custom.bak` to match `.bak` first. The resulting stripped path becomes `file.rs.custom`, which fails language extension detection for `.rs`. Stripping the longest token ensures deterministic de-aliasing regardless of insertion order.

**WHEN TO APPLY**:
- File extension strippers and syntax association tables.
- Route dispatchers in web gateways matching path prefixes (e.g., `/api/v1/auth` vs `/api/v1`).
- Domain-name filtering and ad-blocker domain suffix rules.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub struct IgnoredSuffixes<'a> {
    values: Vec<&'a str>,
}

impl<'a> IgnoredSuffixes<'a> {
    #[must_use]
    pub fn strip_suffix(&self, file_name: &'a str) -> Option<&'a str> {
        // Track the candidate with maximal byte length.
        let mut best: Option<(usize, &'a str)> = None;

        for suffix in self.values.iter() {
            if let Some(stripped) = file_name.strip_suffix(suffix) {
                let len = suffix.len();
                // Replace if no match yet, or current match is strictly longer.
                if best.is_none_or(|(best_len, _)| len > best_len) {
                    best = Some((len, stripped));
                }
            }
        }

        best.map(|(_, stripped)| stripped)
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: First-match early return causes short-token shadowing.
pub fn strip_suffix_broken<'a>(suffixes: &[&str], file_name: &'a str) -> Option<&'a str> {
    for suffix in suffixes {
        if let Some(stripped) = file_name.strip_suffix(suffix) {
            return Some(stripped); // BUG: ".bak" shadows ".custom.bak"!
        }
    }
    None
}
```

**VERIFICATION METHOD**:
Property test asserting that for any set of suffixes $S$ containing both $s_1$ and $s_2$ where $s_1$ is a strict suffix of $s_2$ ($s_2 = k + s_1$), the stripped output for `name + s_2` always produces `name`:
```rust
#[test]
fn verify_longest_suffix_dominance() {
    let mut suffixes = IgnoredSuffixes::default();
    suffixes.add(".bak");
    suffixes.add(".custom.bak");
    assert_eq!(suffixes.strip_suffix("main.rs.custom.bak"), Some("main.rs"));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:35.015Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797408995015",
    "title": "Longest-Prefix/Suffix Dominance in Associative Path Maps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp/bat",
    "source_uri": "https://github.com/sharkdp/bat",
    "source_version": "HEAD",
    "content_hash": "4b5afdbcb23508aaa2622df32876f411922d6bd16fef80d5a34d53f32abd67b2"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:35.015Z"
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
  "auth_token": "7672edf028f71309de7c9cd141fe2b97495289d3184474b14bf188db94fb93fb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
