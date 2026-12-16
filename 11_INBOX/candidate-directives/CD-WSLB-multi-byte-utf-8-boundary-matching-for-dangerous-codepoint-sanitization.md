# Candidate Directive: [CD-WSLB] Multi-Byte UTF-8 Boundary Matching for Dangerous Codepoint Sanitization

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
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Sanitization filters that defend against BiDi (bidirectional text) attacks, zero-width visual spoofing, or terminal escape injection **MUST NOT** decode the entire streaming buffer into heap-allocated `char` vectors or strings prior to inspection. The filter **MUST** perform fixed-window byte slices against lead-byte jump tables and mask patterns (`&[u8]`). Furthermore, multi-byte range checks **MUST** evaluate continuation bytes within explicit range intervals (`0x80..=0xBF`) to prevent false-positive masking of valid non-ASCII scripts (e.g., Arabic, CJK, Cyrillic) sharing the same UTF-8 lead byte.

**WHY**:
Allocating `String` or converting bytes to `Vec<char>` for every terminal stream line degrades throughput from 2+ GB/s to under 50 MB/s. Conversely, naive lead-byte matching (e.g. flagging `0xE2` without validating continuation bytes `0x80` vs `0x81` and exact 3rd-byte offsets) corrupts legitimate characters like `☃` (U+2603), math symbols, or currency signs that share prefix bytes with zero-width format controls (U+2060..U+206F).

**WHEN TO APPLY**:
- Terminal output processors, CLI preview tools, and code review highlighters.
- Ingestion pipelines handling untrusted Git commits, code comments, and shebangs.
- Web application firewalls inspecting raw payloads for Trojan Source (CVE-2021-42574).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[inline(always)]
pub fn is_dangerous_utf8_e2(bytes: &[u8], i: usize) -> bool {
    // E2 lead byte encodes codepoints U+2000 through U+2FFF.
    // We must isolate specifically:
    // U+200B..=U+200F (Zero-Width space/joiners/LRM/RLM) -> E2 80 8B..=8F
    // U+202A..=U+202E (Bidi directional overrides)     -> E2 80 AA..=AE
    // U+2060..=U+2064 (Word joiner, invisible ops)      -> E2 81 A0..=A4
    // U+2066..=U+2069 (Bidi isolate controls)           -> E2 81 A6..=A9
    // U+206A..=U+206F (Deprecated format characters)    -> E2 81 AA..=AF
    matches!(
        (bytes.get(i + 1), bytes.get(i + 2)),
        (Some(0x80), Some(0x8B..=0x8F | 0xAA..=0xAE))
            | (Some(0x81), Some(0xA0..=0xA4 | 0xA6..=0xAF))
    )
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Decoding to char vector creates massive allocations and loses zero-copy streaming;
// or matching only lead-byte replaces valid unicode glyphs.
pub fn sanitize_naive(input: &str) -> String {
    input.chars().map(|c| {
        // High overhead char allocation per codepoint
        if ('\u{200B}'..='\u{200F}').contains(&c) || ('\u{2060}'..='\u{206F}').contains(&c) {
            '\u{FFFD}'
        } else {
            c
        }
    }).collect() // Heap reallocation on every call
}
```

**VERIFICATION METHOD**:
Exhaustive boundary testing across adjacent legitimate Unicode blocks:
```rust

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:16:40.126Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409000126",
    "title": "Multi-Byte UTF-8 Boundary Matching for Dangerous Codepoint Sanitization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sharkdp-bat-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8db9e770390ba18ad8dd39de055d1cd2687791c67553c93282a721264be8265c"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:16:40.126Z"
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
  "auth_token": "2ee97d79262257a35c033934142c84081a0e9f6a60508ff41f8fc14ae33c9a85"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
