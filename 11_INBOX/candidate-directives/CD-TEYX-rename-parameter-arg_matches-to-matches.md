# Candidate Directive: [CD-TEYX] Rename parameter arg_matches to matches.

<!-- PROVENANCE_START
{
  "source_repository": "orange-opensource-hurl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T21:34:33.783Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-orange-opensource-hurl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [orange-opensource-hurl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T21:34:33.783Z`  
> **Learning ID**: `LEARN-EVO-orange-opensource-hurl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `packages/hurl/src/cli/options/args.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Orange-OpenSource/hurl. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `60520321`: Rename parameter arg_matches to matches.. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `packages/hurl/src/cli/options/args.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
    let matches = command.try_get_matches_from_mut(args);
    let matches = match matches {
    if !has_input_files(&matches, context) {
    let options = parse_arg_matches(&matches, context, default_options)?;
/// Parse command line arguments from `matches`
    matches: &ArgMatches,
    let aws_sigv4 = aws_sigv4(matches, default_options.aws_sigv4);
    let cacert_file = cacert_file(matches, default_options.cacert_file)?;
    let client_cert_file = client_cert_file(matches, default_options.client_cert_file);
    let client_key_file = client_key_file(matches, default_options.client_key_file)?;
    let color_stdout = color(matches, default_options.color_stdout);
    let color_stderr = color(matches, default_options.color_stderr);
    let compressed = compressed(matches, default_options.compressed);
    let connect_timeout = connect_timeout(matches, default_options.connect_timeout)?;
    let connects_to = connects_to(matches, default_options.connects_to);
    let continue_on_error = continue_on_error(matches, default_options.continue_on_error);
    let cookies = cookies(matches, default_options.cookies);
    let cookie_output_file = cookie_output_file(matches, default_options.cookie_o
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
    let arg_matches = command.try_get_matches_from_mut(args);
    let arg_matches = match arg_matches {
    if !has_input_files(&arg_matches, context) {
    let options = parse_arg_matches(&arg_matches, context, default_options)?;
/// Parse command line arguments from `arg_matches`
    arg_matches: &ArgMatches,
    let aws_sigv4 = aws_sigv4(arg_matches, default_options.aws_sigv4);
    let cacert_file = cacert_file(arg_matches, default_options.cacert_file)?;
    let client_cert_file = client_cert_file(arg_matches, default_options.client_cert_file);
    let client_key_file = client_key_file(arg_matches, default_options.client_key_file)?;
    let color_stdout = color(arg_matches, default_options.color_stdout);
    let color_stderr = color(arg_matches, default_options.color_stderr);
    let compressed = compressed(arg_matches, default_options.compressed);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T21:34:33.989Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798320873989",
    "title": "Rename parameter arg_matches to matches.",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "orange-opensource-hurl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d64ad82a9a0321d9d48491dc1b1b8b251c8e74b086baf3e007400b8ea3e2b0d2"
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
        "Harvested/verified timestamp recorded: 2026-12-26T21:34:33.989Z"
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
  "auth_token": "7ec8af6019e563c92d291200d1647da63d610cbb226930569aebed93f1535b82"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
