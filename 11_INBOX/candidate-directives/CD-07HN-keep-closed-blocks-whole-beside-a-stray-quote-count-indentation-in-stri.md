# Candidate Directive: [CD-07HN] keep closed blocks whole beside a stray quote, count indentation in stri

<!-- PROVENANCE_START
{
  "source_repository": "kucherenko/jscpd",
  "source_url": "https://github.com/kucherenko/jscpd",
  "source_version": "40ff7dca",
  "license": "MIT",
  "timestamp": "2026-12-31T06:10:24.875Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-kucherenko-jscpd",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [kucherenko/jscpd](https://github.com/kucherenko/jscpd) (Revision: `40ff7dca`).  
> **License**: MIT | **Timestamp**: `2026-12-31T06:10:24.875Z`  
> **Learning ID**: `learn-github-kucherenko-jscpd`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        if one_line && at >= line {
            line = line_end(at).max(at + 1);
            let end = match one_line {
                true => string_end(&text[..line], at, opening).map_or(line, |end| end.min(line)),
                // An escape at the end of the source goes past it.
                false => string_end(text, at, opening).filter(|&end| end <= text.len())?,
            at = line_end(at);
    use super::strings;
        let tokens = tokenize_generic(source, "blood");
            let text = &source[start..end];
            assert!(token.value == text || text.contains('\n'), "{token:?}");
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `825ad503` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T06:10:24.872Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798697424872",
    "title": "keep closed blocks whole beside a stray quote, count indentation in stri",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "kucherenko/jscpd",
    "source_uri": "https://github.com/kucherenko/jscpd",
    "source_version": "HEAD",
    "content_hash": "faadfcb6bb34ae29a6a7504c7b4295a7bf5be99b5a89e793b70d35ab7d6d9b2f"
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
        "Harvested/verified timestamp recorded: 2026-12-31T06:10:24.872Z"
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
  "auth_token": "c2429eec42ec47a094d5fd716ccc11759828c751ceeea88409c3e50abd4e2b23"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
