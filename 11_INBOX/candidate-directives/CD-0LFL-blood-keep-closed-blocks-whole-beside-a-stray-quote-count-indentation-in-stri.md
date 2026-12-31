# Candidate Directive: [CD-0LFL] blood): keep closed blocks whole beside a stray quote, count indentation in stri

<!-- PROVENANCE_START
{
  "source_repository": "kucherenko-jscpd-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T06:10:42.700Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-kucherenko-jscpd-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kucherenko-jscpd-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T06:10:42.700Z`  
> **Learning ID**: `LEARN-EVO-kucherenko-jscpd-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `rust/crates/cpd-tokenizer/src/blood.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in kucherenko/jscpd. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `825ad503`: blood): keep closed blocks whole beside a stray quote, count indentation in strict mode. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `rust/crates/cpd-tokenizer/src/blood.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
use cpd_core::models::Token;
/// out of a string, would turn all the code after it into text. Every `"..."`
/// then ends with its line; blocks and raw strings that close stay whole.
/// [`strings`], `None` when one never ends. With `recover` it ends with its
fn find_strings(source: &str, recover: bool) -> Option<Vec<Range<usize>>> {
    // An escape at the end of the text goes past it.
    let end_in =
        |text: &[u8], at, opening| string_end(text, at, opening).filter(|&end| end <= text.len());
    // The end of the line of `at`, and that of its text without a `\r`.
    let (mut line, mut line_text) = (0, 0);
    // Whether a block or a raw string may go on over lines: one that never
    // closes was read to the end of the source, once is enough.
    let mut whole = true;
        if at >= line {
            let len = source[at..].find('\n').unwrap_or(rest.len());
            line = at + len.max(1);
            line_text = at + source[at..at + len].trim_end_matches('\r').len();
            let long = matches!(opening.0, Open::Block | Open::Raw(_));
            let end = match recover {
                false => end_in(text, at, opening)?,
                true => {
            
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
/// out of a string, would turn all the code after it into text. Every string
/// then ends with its line.
/// [`strings`], `None` when one never ends. With `one_line` it ends with its
fn find_strings(source: &str, one_line: bool) -> Option<Vec<Range<usize>>> {
    let line_end = |at: usize| {
        let line = source[at..].split('\n').next().unwrap_or_default();
        at + line.trim_end_matches('\r').len()
    };
    let mut line = 0;

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T06:10:42.939Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798697442939",
    "title": "blood): keep closed blocks whole beside a stray quote, count indentation in stri",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kucherenko-jscpd-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a08eb891b4804115a702ee469dd328b4d86beccc707f22dcf5093c919b202dc4"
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
        "Harvested/verified timestamp recorded: 2026-12-31T06:10:42.940Z"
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
  "auth_token": "f65f5ca95665bd9427dcfc09ed9f06dec75eb08ab890eccabcd7949eefc928bf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
