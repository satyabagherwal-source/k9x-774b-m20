# Candidate Directive: [CD-L8K0] UTF-8 Character-Boundary Truncation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "nasiko-labs-nasiko-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T08:31:17.750Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nasiko-labs-nasiko-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nasiko-labs-nasiko-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T08:31:17.750Z`  
> **Learning ID**: `LEARN-EVO-nasiko-labs-nasiko-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T08:31:17.903Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796459477903",
    "title": "UTF-8 Character-Boundary Truncation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nasiko-labs-nasiko-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "17da3d6c00005ee12e4bb4cf383b64fe68b32870adc92165d2bae17765b662e8"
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
        "Harvested/verified timestamp recorded: 2026-12-05T08:31:17.903Z"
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
  "auth_token": "752c9e16ad6c64b44eed3f6a8cc28da2bfeb9b97f2bcbf62dd3017c7dc99e103"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
