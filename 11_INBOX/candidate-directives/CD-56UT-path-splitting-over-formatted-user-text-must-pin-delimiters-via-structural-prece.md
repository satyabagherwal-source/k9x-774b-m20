# Candidate Directive: [CD-56UT] Path Splitting Over Formatted User Text Must Pin Delimiters via Structural Precedence

<!-- PROVENANCE_START
{
  "source_repository": "codewhale-hq/Codewhale",
  "source_url": "https://github.com/Hmbown/Codewhale",
  "source_version": "0ce734e6",
  "license": "MIT",
  "timestamp": "2026-12-16T08:51:11.477Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-codewhale-hq-codewhale",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [codewhale-hq/Codewhale](https://github.com/Hmbown/Codewhale) (Revision: `0ce734e6`).  
> **License**: MIT | **Timestamp**: `2026-12-16T08:51:11.477Z`  
> **Learning ID**: `learn-github-codewhale-hq-codewhale`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing structured targets from formatted text containing ambient delimiters (such as spaces or separator keywords like `" at "`), the parser MUST NOT use simple terminal splits (`rsplit_once` or `split_once`) without first validating whether candidate substrings satisfy absolute structural path predicates. Parsing MUST attempt prefix and candidate extraction matching absolute platform path signatures before falling back to legacy delimiters.

**WHY**:
Real-world filenames on modern OSes frequently contain spaces and target-like phrases (e.g., macOS default screen captures: `Screenshot 2026-09-28 at 9.18.11 AM.png`). Using `rsplit_once(" at ")` truncates the true filename to `9.18.11 AM.png`, dropping the directory prefix and base name. This breaks downstream context loading, image attachments, and tool calls.

**WHEN TO APPLY**:
Apply to any parser, tokenizer, or context resolver extracting filesystem paths, URIs, or compound references from natural language user input or semi-structured markup.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[must_use]
pub fn extract_path_from_descriptor<'a>(input: &'a str) -> &'a str {
    let trimmed = input.trim();
    if is_absolute_path_signature(trimmed) {
        return trimmed;
    }

    // Identify candidate splits based on structural absolute path signatures
    trimmed
        .match_indices(" at ")
        .map(|(idx, sep)| &trimmed[idx + sep.len()..])
        .find(|candidate| is_absolute_path_signature(candidate))
        // Fallback gracefully to rightmost split only if no valid absolute path candidate matched
        .or_else(|| trimmed.rsplit_once(" at ").map(|(_, path)| path))
        .unwrap_or(trimmed)
}

#[inline]
fn is_absolute_path_signature(path: &str) -> bool {
    let bytes = path.as_bytes();
    if bytes.is_empty() {
        return false;
    }
    // Unix root, home expansion, or Windows drive letter / UNC prefix
    bytes[0] == b'/' 
        || bytes[0] == b'\\' 
        || bytes[0] == b'~'
        || (bytes.len() >= 3 
            && bytes[0].is_ascii_alphabetic() 
            && bytes[1] == b':' 
            && (bytes[2] == b'\\' || bytes[2] == b'/'))
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Naive splitting that truncates filenames containing delimiter keywords
pub fn extract_path_naive(input: &str) -> &str {
    // FAILS on "Screenshot 2026-09-28 at 9.18.11 AM.png" -> yields "9.18.11 AM.png"
    input.rsplit_once(" at ").map(|(_, path)| path).unwrap_or(input)
}
```

**VERIFICATION METHOD**:
Unit testing with realistic fixtures across Unix and Windows path conventions containing `" at "` tokens, verifying exact round-trip identity without path truncation.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:51:11.477Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797411071477",
    "title": "Path Splitting Over Formatted User Text Must Pin Delimiters via Structural Precedence",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "codewhale-hq/Codewhale",
    "source_uri": "https://github.com/Hmbown/Codewhale",
    "source_version": "HEAD",
    "content_hash": "49696f74f26f2f93db1615a2c1a24f9269d3d57fe09709e7ac50436e5d764b6b"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:51:11.477Z"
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
  "auth_token": "742b9d4b33779a1abf09ce72f6e659829328f766d8283feba104cd1c669debe6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
