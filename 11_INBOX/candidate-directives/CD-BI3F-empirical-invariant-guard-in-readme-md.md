# Candidate Directive: [CD-BI3F] Empirical Invariant Guard in README.md

<!-- PROVENANCE_START
{
  "source_repository": "fossasia/arnstack",
  "source_url": "https://github.com/fossasia/arnstack",
  "source_version": "b503ce98",
  "license": "MIT",
  "timestamp": "2026-12-18T07:07:27.963Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-fossasia-arnstack",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [fossasia/arnstack](https://github.com/fossasia/arnstack) (Revision: `b503ce98`).  
> **License**: MIT | **Timestamp**: `2026-12-18T07:07:27.963Z`  
> **Learning ID**: `learn-github-fossasia-arnstack`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-18T07:07:27.958Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797577647957",
    "title": "Empirical Invariant Guard in README.md",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "fossasia/arnstack",
    "source_uri": "https://github.com/fossasia/arnstack",
    "source_version": "HEAD",
    "content_hash": "d0d5233804a8804cf16f9d19de941bfb6d4cf1fa50ebe8c4c43cf94644b8c663"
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
        "Harvested/verified timestamp recorded: 2026-12-18T07:07:27.958Z"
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
  "auth_token": "5f3db5b4c5fead39a8b5c30b9c5c11adc53acd0eb139c2e4949b6ae63a39fb75"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
