# Candidate Directive: [CD-BXYP] Empirical Invariant Guard in README.md

<!-- PROVENANCE_START
{
  "source_repository": "fossasia-arnstack-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T07:07:48.344Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-fossasia-arnstack-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fossasia-arnstack-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T07:07:48.344Z`  
> **Learning ID**: `LEARN-EVO-fossasia-arnstack-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in fossasia/arnstack. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `b503ce98`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
[![Animated diagram: a BRD is planned in phases and checked by a fresh reviewer. Sub-agents build, the orchestrator verifies each report, fresh sessions review and test, and each phase ships as one pull request.](docs/explainer/brd-to-production.gif)](https://fossasia.github.io/arnstack/explainers/brd-to-production.html)
[Arnstack](https://fossasia.github.io/arnstack/) · [Quick start](https://fossasia.github.io/arnstack/quick-start/) · [Workflow diagrams](https://fossasia.github.io/arnstack/workflows/) · [CLI reference](https://fossasia.github.io/arnstack/commands/)
npm install -g github:fossasia/arnstack
| One project without a global CLI | `npx --yes github:fossasia/arnstack setup` |
[Using multiple projects and updating skills](https://fossasia.github.io/arnstack/quick-start/#use-multiple-projects)
[![Animated diagram: one small bug stays in one session. Several issues go to the orchestrator, which groups them, has the plan checked, gives each group a helper, verifies the evidence and asks fresh sessions to review and test before a pull request.](docs/explainer/issue-triage.gif)](https://fossasia.github.io/arnstack/explainers/issue-triage.html)
| [Fix an issue](https://fossasia.
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
[![Animated diagram: a BRD is planned in phases and checked by a fresh reviewer. Sub-agents build, the orchestrator verifies each report, fresh sessions review and test, and each phase ships as one pull request.](docs/explainer/brd-to-production.gif)](https://angarkar.tech/arnstack/explainers/brd-to-production.html)
[Arnstack](https://angarkar.tech/arnstack/) · [Quick start](https://angarkar.tech/arnstack/quick-start/) · [Workflow diagrams](https://angarkar.tech/arnstack/workflows/) · [CLI reference](https://angarkar.tech/arnstack/commands/)
npm install -g github:ArnavBallinCode/arnstack
| One project without a global CLI | `npx --yes github:ArnavBallinCode/arnstack setup` |
[Using multiple projects and updating skills](https://angarkar.tech/arnstack/quick-start/#use-multiple-projects)
[![Animated diagram: one small bug stays in one session. Several issues go to the orchestrator, which groups them, has the plan checked, gives each group a helper, verifies the evidence and asks fresh sessions to review and test before a pull request.](docs/explainer/issue-triage.gif)](https://angarkar.tech/arnstack/explainers/issue-triage.html)
| [Fix an issue](https://angarkar.tech/arnstack/workflo
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `b503ce98` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T07:07:48.522Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797577668522",
    "title": "Empirical Invariant Guard in README.md",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fossasia-arnstack-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d0d5233804a8804cf16f9d19de941bfb6d4cf1fa50ebe8c4c43cf94644b8c663"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-18T07:07:48.523Z"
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
  "auth_token": "844108a365d997c10fda11e3613f76a7cddc6c60be9a1e814ff7097a61c2b23c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
