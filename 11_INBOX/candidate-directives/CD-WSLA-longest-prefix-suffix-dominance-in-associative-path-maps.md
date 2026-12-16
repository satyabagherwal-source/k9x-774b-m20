# Candidate Directive: [CD-WSLA] Longest-Prefix/Suffix Dominance in Associative Path Maps

<!-- PROVENANCE_START
{
  "source_repository": "sharkdp-bat-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:16:39.950Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sharkdp-bat-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sharkdp-bat-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:16:39.950Z`  
> **Learning ID**: `LEARN-EVO-sharkdp-bat-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:40.122Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409000122",
    "title": "Longest-Prefix/Suffix Dominance in Associative Path Maps",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp-bat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "66f75cfc02946a48d4caacb67ca67c49de0719b3f28a0f9bf4d0c1c98a4503fb"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:40.123Z"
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
  "auth_token": "a46d27f4004b1a7d76ce09e96477e552eab2293fa33cb9994575c9698316f75e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
