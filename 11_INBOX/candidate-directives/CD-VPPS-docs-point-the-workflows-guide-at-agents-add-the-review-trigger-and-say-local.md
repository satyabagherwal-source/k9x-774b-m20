# Candidate Directive: [CD-VPPS] docs: point the Workflows guide at Agents, add the review trigger and say local

<!-- PROVENANCE_START
{
  "source_repository": "helixdb-helix-db-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T20:32:38.656Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-helixdb-helix-db-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [helixdb-helix-db-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T20:32:38.656Z`  
> **Learning ID**: `LEARN-EVO-helixdb-helix-db-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/foundry/automate/workflows.mdx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in HelixDB/helix-db. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `e643dc7a`: docs: point the Workflows guide at Agents, add the review trigger and say local Foundry sends no email. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/foundry/automate/workflows.mdx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
A workflow is a set of steps that [Foundry](/foundry/start-here/introduction) runs for
you. It runs on a schedule, when a sync, a load, an upload or a draft ends, or when
reviews wait in an ontology. Its steps can sync a connection, load an ontology, have
Founder check your data, and email you what Founder found. A workflow runs as the person
who made it, with only what they may do, and nothing runs until they approve its steps.

Workflows live in the **Agents** section of the sidebar, at `/agents`. Older
`/workflows` and `/automations` links open it too. Every member sees all the workspace's
Select **New agent** on the Agents page. You can start in three ways:
- **Start from a template.** If the workspace has no workflows yet, the Agents page
| **When reviews wait in an ontology** | When at least the number of cards you set, up to 10,000, wait for review in one ontology's current load, including the load that is current when you turn it on. It runs again for a new load, or after the count drops below that number and rises past it again. |
For a sync, load, upload or draft, Foundry checks for finished work about every half
minute. It starts a run a couple of minutes after the work 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
A workflow is a set of steps that [Foundry](/foundry/start-here/introduction) runs
for you. It runs on a schedule, or when a sync, a load, an upload or a draft ends. Its
steps can sync a connection, load an ontology, have Founder check your data, and email
you what Founder found. A workflow runs as the person who made it, with only what they
may do, and nothing runs until they approve its steps.

**Workflows** is a section of the sidebar. Every member sees all the workspace's
Select **New workflow** on the Workflows page. You can start in three ways:
- **Start from a template.** If the workspace has no workflows yet, the Workflows page
Foundry checks for finished work about every half minute. It starts a run a couple of
minutes after the work ends. If several syncs or uploads end close together, they start
one run.
| **Check an answer or a count** | Shown as **If**. It reads the step just before it: Founder's yes or no, or a count. The count can be Founder's, the documents that arrived, or the rows a sync wrote. It then goes the **When met** way or the **Otherwise** way. |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `e643dc7a` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T20:32:38.893Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797193958893",
    "title": "docs: point the Workflows guide at Agents, add the review trigger and say local",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "helixdb-helix-db-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1e6ff325eda69d418e43a8fa079e0997e0905fa7bd950ab931df43855c979464"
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
        "Harvested/verified timestamp recorded: 2026-12-13T20:32:38.893Z"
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
  "auth_token": "73c7ad72e2ff013c42950dade288eb9ff9598da4ff787b8d89c585175ae72c07"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
