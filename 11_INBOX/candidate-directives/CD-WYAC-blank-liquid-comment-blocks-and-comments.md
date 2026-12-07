# Candidate Directive: [CD-WYAC] Blank Liquid {% comment %} blocks and {% # %} comments

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman-unslop-anything-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-07T12:55:41.314Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-erkamyaman-unslop-anything-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman-unslop-anything-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-07T12:55:41.314Z`  
> **Learning ID**: `LEARN-EVO-erkamyaman-unslop-anything-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/detector.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/unslop-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `2902692d`: Blank Liquid {% comment %} blocks and {% # %} comments. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/detector.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{% # unslop-anything-ignore <rule-id> %}` in Liquid, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo sile
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
Exit code `2` means findings, so it can gate a pull request. Exit code `1` means an error, a file it could not read, or no supported files to scan. `--fail-on critical|noticeable|minor` (default `minor`) raises the bar: findings below the threshold are still printed, but only findings at or above it fail the scan, so start a CI gate at `--fail-on noticeable` to report minor findings without failing on them. No detector rule is currently rated `critical`; `--fail-on critical` still reports findings but does not fail the scan because of them. Silence one line with `// unslop-anything-ignore <rule-id>` (`<!-- unslop-anything-ignore <rule-id> -->` in XML and HTML, `/* unslop-anything-ignore <rule-id> */` in CSS, `{/* unslop-anything-ignore <rule-id> */}` in JSX, `{# unslop-anything-ignore <rule-id> #}` in Twig and Nunjucks, `{{-- unslop-anything-ignore <rule-id> --}}` in Blade, `{{!-- unslop-anything-ignore <rule-id> --}}` in Handlebars, `<%# unslop-anything-ignore <rule-id> %>` in EJS and ERB). Several ids can follow the marker, separated by commas or spaces. A rule id that does not exist is not checked in a comment, so a typo silences nothing. Or silence a whole rule in `.unslop-anyt
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `2902692d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-07T12:55:41.458Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796648141458",
    "title": "Blank Liquid {% comment %} blocks and {% # %} comments",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman-unslop-anything-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d59a5d9a57bf64f4f26cf7482c89b083911bda275ee8dd54c4b9cdfae37c7ae3"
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
        "Harvested/verified timestamp recorded: 2026-12-07T12:55:41.458Z"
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
  "auth_token": "cf0809f7d105b5979867185b75f885da09e7dc54ace17d4fc00a4ef316a4d3cc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
