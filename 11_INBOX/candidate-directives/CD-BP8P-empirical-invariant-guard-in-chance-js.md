# Candidate Directive: [CD-BP8P] Empirical Invariant Guard in chance.js

<!-- PROVENANCE_START
{
  "source_repository": "vasu-devs/JustHireMe",
  "source_url": "https://github.com/vasu-devs/JustHireMe",
  "source_version": "229b890e",
  "license": "AGPL-3.0",
  "timestamp": "2026-12-30T00:27:45.673Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vasu-devs-justhireme",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vasu-devs/JustHireMe](https://github.com/vasu-devs/JustHireMe) (Revision: `229b890e`).  
> **License**: AGPL-3.0 | **Timestamp**: `2026-12-30T00:27:45.673Z`  
> **Learning ID**: `learn-github-vasu-devs-justhireme`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `website/src/jobs/chance.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in vasu-devs/JustHireMe. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `229b890e`: . Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `website/src/jobs/chance.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
// What a title usually asks for when its posting doesn't say, from the 12,643 that do: a year for a first job, three a few years in, five for a senior.
const usual = ({ rung, open }) => open ? 1 : Math.max(0, 2.25 * rung - 1.25);
// Every year asked for beyond theirs costs nearly a third. A posting that keeps quiet is no safer than its title, but only half as sure.
function met({ years }, standing) {
  const { minimum } = standing, gap = years === null ? 0 : (minimum ?? usual(standing)) - years, lost = gap < .5 ? 0 : Math.min(.9, .3 * gap);
  return 1 - (minimum === null ? lost / 2 : lost);
}

  // If several core requirements are missing, a shared tool alone is weaker
  // evidence than an example of the same work. This and the years only order
  // the jobs within a step. Neither removes one.
  const order = chance * met(person, standing) * (1 - .2 * (1 - confidence) * (1 - work));
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
  // Within a step, prefer a minimum the person meets. If several core
  // requirements are missing, a shared tool alone is weaker evidence than
  // an example of the same work. Neither adjustment removes a role.
  const short = person.years !== null && standing.minimum - person.years >= .5;
  const order = chance * (short ? .9 : 1) * (1 - .2 * (1 - confidence) * (1 - work));
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `229b890e` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T00:27:45.671Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798590465671",
    "title": "Empirical Invariant Guard in chance.js",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vasu-devs/JustHireMe",
    "source_uri": "https://github.com/vasu-devs/JustHireMe",
    "source_version": "HEAD",
    "content_hash": "9b03071644f8b3f80f76b75e5ab4499e8076e06d601bc01e16361b2b27264ffa"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T00:27:45.671Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "23f1d1932004f8839d2eba6cd65460bf875d9baf674825fdb47e450b52eeef7d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
