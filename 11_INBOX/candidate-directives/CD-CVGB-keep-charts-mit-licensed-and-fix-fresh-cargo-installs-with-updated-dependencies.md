# Candidate Directive: [CD-CVGB] Keep charts MIT-licensed and fix fresh Cargo installs with updated dependencies

<!-- PROVENANCE_START
{
  "source_repository": "sqlpage-sqlpage-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T23:33:57.015Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-sqlpage-sqlpage-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [sqlpage-sqlpage-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T23:33:57.015Z`  
> **Learning ID**: `LEARN-EVO-sqlpage-sqlpage-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in sqlpage/SQLPage. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3d64627e`: Keep charts MIT-licensed and fix fresh Cargo installs with updated dependencies. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Development error pages highlight the failing SQL expression or statement with its original line numbers and include a copyable report. Template errors show the template location and the SQL that produced the affected component. SQLite and PostgreSQL error positions in generated SQL appear with the query sent to the database. Production error pages give visitors a reference to share with the site owner. Use `environment = "production"` on public sites because development reports can include form values and request headers.
- Unhandled SQL errors before the response starts return HTTP 500 in development as they already did in production. Clients can request JSON or NDJSON error responses. Once streaming starts, the HTTP status cannot change.
- The `table` component can fetch and display HTML fragments in selected columns using `embed`. Custom card and modal templates that load fragments should replace `data-pre-init="card"` with `data-pre-init="embed"` and mark the content and loading placeholder with `data-embed-content` and `data-embed-loading`.
- Charts use the last MIT-licensed ApexCharts release (4.7.0). The download menu moves to the chart header, and numeric axes can show f
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Development error pages highlight the failing SQL expression or statement with its original line numbers and include a copyable report. Template errors show the template location and the SQL that produced the affected component. SQLite and PostgreSQL error positions in generated SQL appear with the query sent to the database. Production error pages give visitors a reference to share with the site owner.
- The `table` component can fetch and display HTML fragments in selected columns using `embed`.
- Components can use 293 new icon names, including `chart-gantt`, `brain-ai`, and `home-pin`. If you use `align-justified`, change it to `align-left-justified`.
- `sqlpage.send_mail` preserves quoted local parts in email addresses and handles SMTP replies and message bodies more safely, including when using STARTTLS.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3d64627e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T23:33:57.177Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797204837177",
    "title": "Keep charts MIT-licensed and fix fresh Cargo installs with updated dependencies",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "sqlpage-sqlpage-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "9f80b32ed2077aa22a0f3a9ae48554abde154933e910d56bb4cf9f3cb76e31fa"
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
        "Harvested/verified timestamp recorded: 2026-12-13T23:33:57.178Z"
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
  "auth_token": "1374d746d365be1ac11fd5f86a21a4a63a22654df2e0b46dc096d99d814b2bd5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
