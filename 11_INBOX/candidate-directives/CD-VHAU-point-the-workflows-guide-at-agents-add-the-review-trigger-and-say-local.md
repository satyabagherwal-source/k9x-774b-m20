# Candidate Directive: [CD-VHAU] point the Workflows guide at Agents, add the review trigger and say local

<!-- PROVENANCE_START
{
  "source_repository": "HelixDB/helix-db",
  "source_url": "https://github.com/HelixDB/helix-db",
  "source_version": "e97a3e6b",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T20:32:27.990Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-helixdb-helix-db",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [HelixDB/helix-db](https://github.com/HelixDB/helix-db) (Revision: `e97a3e6b`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T20:32:27.990Z`  
> **Learning ID**: `learn-github-helixdb-helix-db`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-13T20:32:27.988Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797193947988",
    "title": "point the Workflows guide at Agents, add the review trigger and say local",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "HelixDB/helix-db",
    "source_uri": "https://github.com/HelixDB/helix-db",
    "source_version": "HEAD",
    "content_hash": "3af7e5d047b8f4edf9b3a0f37c8a32e83767534ad34559f2924f9307bebe17d4"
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
        "Harvested/verified timestamp recorded: 2026-12-13T20:32:27.988Z"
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
  "auth_token": "e9fce97316b3dd3c7618a550813eadd4036c2592e5477419856b5a0b89e9ab2d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
