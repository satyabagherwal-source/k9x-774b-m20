# Candidate Directive: [CD-KGQD] UTF-8 Character-Boundary Truncation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "Nasiko-Labs/nasiko",
  "source_url": "https://github.com/Nasiko-Labs/nasiko",
  "source_version": "983e2188",
  "license": "NOASSERTION",
  "timestamp": "2026-12-05T08:30:41.845Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nasiko-labs-nasiko",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Nasiko-Labs/nasiko](https://github.com/Nasiko-Labs/nasiko) (Revision: `983e2188`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-05T08:30:41.845Z`  
> **Learning ID**: `learn-github-nasiko-labs-nasiko`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When truncating untrusted text to a maximum byte length (such as prompt inputs, tool metadata, or HTTP payloads), the truncation algorithm MUST NOT slice directly at arbitrary byte indices without backing up to the nearest valid UTF-8 character boundary. Truncation MUST use `str::is_char_boundary(index)` or language-native code point iteration.

**WHY**:
UTF-8 encodes scalar values in sequences ranging from 1 to 4 bytes. Slicing directly into a multibyte sequence (such as an emoji or non-ASCII character) produces invalid UTF-8 bytes. In Rust, direct slicing via `&str[..max]` triggers an unrecoverable panic (`byte index X is not a char boundary; it is inside 'Y' (bytes Z..W)`), causing thread termination and Denial of Service in worker routines. In Node.js or Go, it can produce replacement characters (`U+FFFD`), corrupting downstream JSON protocols or invalidating token counting limits.

**WHEN TO APPLY**:
Apply to all model context managers, prompt-chaining gateways, MCP aggregators, webhook loggers, and header boundaries across any language interacting with raw byte limits.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
pub fn truncate_bytes_safe(text: &str, max_bytes: usize) -> &str {
    if text.len() <= max_bytes {
        return text;
    }
    let mut end = max_bytes;
    // Walk backward until hitting the start byte of a UTF-8 codepoint
    while !text.is_char_boundary(end) {
        end -= 1;
    }
    &text[..end]
}

pub fn cap_tool_description(description: &str, max_bytes: usize) -> &str {
    truncate_bytes_safe(description, max_bytes)
}
```

**NEGATIVE CONSTRAINT**:
```rust
// NEVER slice strings by raw byte offset
pub fn unsafe_truncate(text: &str, max_bytes: usize) -> &str {
    // PANIC HAZARD: If max_bytes lands in the middle of a multibyte UTF-8 character
    // this causes an immediate thread panic and crashes Axum/Tokio request tasks.
    if text.len() > max_bytes {
        &text[..max_bytes]
    } else {
        text
    }
}
```

**VERIFICATION METHOD**:
```rust
#[test]
fn test_char_boundary_resilience() {
    // 🦀 is 4 bytes: [0xF0, 0x9F, 0xA6, 0x80]
    let input = "Rust 🦀 Systems";
    // Byte offset 6 lands directly inside the crab emoji
    let capped = truncate_bytes_safe(input, 6);
    assert_eq!(capped, "Rust ");
    assert!(std::str::from_utf8(capped.as_bytes()).is_ok());
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:30:41.844Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459441844",
    "title": "UTF-8 Character-Boundary Truncation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Nasiko-Labs/nasiko",
    "source_uri": "https://github.com/Nasiko-Labs/nasiko",
    "source_version": "HEAD",
    "content_hash": "6538745dad757efd62cc569ee73fef642b83fd8df2b06e1212804939e9fca856"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:30:41.844Z"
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
  "auth_token": "4a1e49043ef59b86700469301c123a0455a0bcc46036859b5745abb4e19f15b8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
