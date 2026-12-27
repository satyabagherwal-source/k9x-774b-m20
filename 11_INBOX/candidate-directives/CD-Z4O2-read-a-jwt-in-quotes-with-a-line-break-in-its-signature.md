# Candidate Directive: [CD-Z4O2] Read a JWT in quotes with a line break in its signature

<!-- PROVENANCE_START
{
  "source_repository": "bee-san/Ciphey",
  "source_url": "https://github.com/bee-san/Ciphey",
  "source_version": "3f3d9519",
  "license": "MIT",
  "timestamp": "2026-12-27T17:42:44.066Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bee-san-ciphey",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bee-san/Ciphey](https://github.com/bee-san/Ciphey) (Revision: `3f3d9519`).  
> **License**: MIT | **Timestamp**: `2026-12-27T17:42:44.066Z`  
> **Learning ID**: `learn-github-bee-san-ciphey`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/decoders/tokens.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in bee-san/Ciphey. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3f3d9519`: Read a JWT in quotes with a line break in its signature. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/decoders/tokens.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
/// The marks that a token can be between: quotes, brackets and the tags of HTML.
const MARKS: [(char, char); 9] = [
    ('"', '"'),
    ('\'', '\''),
    ('`', '`'),
    ('\u{201c}', '\u{201d}'),
    ('\u{2018}', '\u{2019}'),
    ('(', ')'),
    ('[', ']'),
    ('<', '>'),
    ('>', '<'),
];

    let signature = &text[end..signature_end(text, start, end)];
/// Where the signature ends that starts at `from`, of the token of `text` that starts at `start`. It
/// goes on after a line break if a program broke the line, and not if a word follows.
fn signature_end(text: &str, start: usize, from: usize) -> usize {
    let mut line = text[start..from]
        .rfind('\n')
        .map_or(start, |at| start + at + 1);
        let is_alone = text[next_end..]
            .chars()
            .next()
            .is_none_or(|c| c.is_ascii_whitespace() || closes(&text[..start], c));
/// Whether `mark` ends what a mark in `before` began, as the second quote does.
fn closes(before: &str, mark: char) -> bool {
    MARKS
        .iter()
        .any(|&(open, close)| close == mark && before.contains(open))
}

    #[test]
    fn a_token_between_marks_is_found_with_a_line_break_in_its_signature() {
  
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let line = text[start..end]
        .rfind('\n')
        .map_or(start, |at| start + at + 1);
    let signature = &text[end..signature_end(text, line, end)];
/// Where the signature ends that starts at `from`, in the line of `text` that starts at `line`. It goes
/// on after a line break if a program broke the line, and not if a word follows.
fn signature_end(text: &str, mut line: usize, from: usize) -> usize {
        let is_alone = bytes.get(next_end).is_none_or(u8::is_ascii_whitespace);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3f3d9519` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T17:42:44.063Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798393364063",
    "title": "Read a JWT in quotes with a line break in its signature",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bee-san/Ciphey",
    "source_uri": "https://github.com/bee-san/Ciphey",
    "source_version": "HEAD",
    "content_hash": "f7041785466b0bd794f75792dd492c69a5ac09fc198a74357fd1ec090375b6b5"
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
        "Harvested/verified timestamp recorded: 2026-12-27T17:42:44.063Z"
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
  "auth_token": "9cd872332939db89d9486e58b5107c30a1aacc95d35b09991ef8056b1d9bba76"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
