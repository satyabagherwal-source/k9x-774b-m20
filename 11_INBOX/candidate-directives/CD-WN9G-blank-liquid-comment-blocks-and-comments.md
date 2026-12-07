# Candidate Directive: [CD-WN9G] Blank Liquid {% comment %} blocks and {% # %} comments

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/unslop-anything",
  "source_url": "https://github.com/erkamyaman/unslop-anything",
  "source_version": "88363dd5",
  "license": "MIT",
  "timestamp": "2026-12-07T12:55:27.172Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-unslop-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) (Revision: `88363dd5`).  
> **License**: MIT | **Timestamp**: `2026-12-07T12:55:27.172Z`  
> **Learning ID**: `learn-github-erkamyaman-unslop-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-07T12:55:27.170Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796648127170",
    "title": "Blank Liquid {% comment %} blocks and {% # %} comments",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/unslop-anything",
    "source_uri": "https://github.com/erkamyaman/unslop-anything",
    "source_version": "HEAD",
    "content_hash": "d59a5d9a57bf64f4f26cf7482c89b083911bda275ee8dd54c4b9cdfae37c7ae3"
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
        "Harvested/verified timestamp recorded: 2026-12-07T12:55:27.170Z"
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
  "auth_token": "f9ec70dd9c9988c7c1007a495f50a2e886ad378c47c83caee59cd01daa41fdc5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
