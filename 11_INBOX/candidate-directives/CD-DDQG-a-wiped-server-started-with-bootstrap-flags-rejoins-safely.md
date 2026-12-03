# Candidate Directive: [CD-DDQG] a wiped server started with bootstrap flags rejoins safely

<!-- PROVENANCE_START
{
  "source_repository": "liftbridge-io/liftbridge",
  "source_url": "https://github.com/liftbridge-io/liftbridge",
  "source_version": "f11b4395",
  "license": "Apache-2.0",
  "timestamp": "2026-12-03T09:17:50.152Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-liftbridge-io-liftbridge",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [liftbridge-io/liftbridge](https://github.com/liftbridge-io/liftbridge) (Revision: `f11b4395`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-03T09:17:50.152Z`  
> **Learning ID**: `learn-github-liftbridge-io-liftbridge`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CHANGELOG.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in liftbridge-io/liftbridge. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c097f7a4`: server): a wiped server started with bootstrap flags rejoins safely. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CHANGELOG.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  - **Admission:** the metadata records the servers that take part in the
    cluster (their first join, or a bootstrapping server asking once it
    runs). Only a new join from an admitted server resets it. Each join
    carries a nonce, so a retried join whose answer was lost gets the same
    answer.
  - **Servers started with bootstrap flags:**
    - **Peers mode** (`raft.bootstrap.peers`): a server without state
      bootstraps and also joins in the background, holding its partitions
      until it's admitted.
    - **Seed mode** (`raft.bootstrap.seed`): a server without state asks the
      other servers in `clustering.seeds` first. If one has cluster state, it
      joins instead of starting a second cluster. It bootstraps only once all
      of them answered that they have none (an answer counts only from the
      seed's address), and waits (logging why) while any hasn't. A seed with
      no other seeds asks for 5 seconds; a seed with no secret bootstraps at
      once.
  - **Shipped deployments:** `k8s/` and `docker/dev-cluster` now start the
    servers a cluster is created with in peers mode. In k8s, the fixed
    `INITIAL_REPLICAS` sets that list; pods added later jo
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  - **Not covered yet:** a wiped server started with `raft.bootstrap.seed` or
    `raft.bootstrap.peers` bootstraps instead of joining.
  - **Upgrade:** the fix adds a metadata operation that servers built before
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c097f7a4` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T09:17:50.150Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796289470150",
    "title": "a wiped server started with bootstrap flags rejoins safely",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "liftbridge-io/liftbridge",
    "source_uri": "https://github.com/liftbridge-io/liftbridge",
    "source_version": "HEAD",
    "content_hash": "b36626c96c0f51929d442eb766339a1a3973469ef3c60003e381a8f704f117e0"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-03T09:17:50.150Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "6536e7c312bfb6faed929e3b496c8b46b346eca8b26073cfb5541423c55d0ff1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
