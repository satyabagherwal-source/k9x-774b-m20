# Candidate Directive: [CD-ODX6] Distributed Hierarchy Aggregate Metric Equivalence Invariant

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "145a597d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-29T09:41:49.818Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `145a597d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-29T09:41:49.818Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When an orchestration node or query server gathers operational or telemetry metrics across an internal container hierarchy (e.g., a data manager containing $N$ virtual or replica segments), query accounting metrics **MUST** resolve cardinality using the precise leaf element count rather than the parent container count. Specifically:
$$\text{numElementsQueried} \ge \text{numElementsPruned} + \text{numElementsProcessed}$$

**WHY**:
If `numElementsQueried` is incremented by counting the root manager reference ($1$), while downstream query pruning and execution routines expand the manager and record metrics based on physical leaf segments ($K > 1$), monitoring systems observe the mathematical impossibility: $\text{numSegmentsPruned} > \text{numSegmentsQueried}$. This invalidates automated cluster health heuristics, autoscalers, and query regression alerts.

**WHEN TO APPLY**:
Applies to any distributed scatter-gather system, query execution planner, partition manager, or multi-tenant database where containers encapsulate multiple physical shards or replicas (e.g., dual-replica segment data managers, virtual partitions).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
public interface SegmentDataManager {
    /**
     * Returns the number of physical reportable segments managed by this container.
     * Defaults to 1 for standard single-segment managers.
     */
    default int getNumReportableSegments() {
        return 1;
    }
}

// In the Server Query Executor gathering accounting statistics:
int numSegmentsQueried = 0;
for (SegmentDataManager dataManager : segmentDataManagers) {
    numSegmentsQueried += dataManager.getNumReportableSegments();
}
// Guarantees numSegmentsQueried >= numSegmentsPruned + numSegmentsProcessed
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Container size cardinality mismatch
int numSegmentsQueried = segmentDataManagers.size(); // Returns 1 even if manager holds 5 sub-segments
// Downstream pruning evaluates each sub-segment independently:
// numSegmentsPrunedByServer can become > numSegmentsQueried!
```

**VERIFICATION METHOD**:
Verify using unit tests on query execution execution contexts (`SingleTableExecutionInfoTest`) asserting that when a multi-segment or virtual segment data manager is registered, `numSegmentsQueried` strictly equals the sum of `numSegmentsPruned` and `numSegmentsProcessed`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T09:41:49.817Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798537309817",
    "title": "Distributed Hierarchy Aggregate Metric Equivalence Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "ed395652c79f5e24492df5002d91062f6ae7d8e46068719913cf076b8537c977"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.75,
      "tier": "TIER_2_OFFICIAL_ECOSYSTEM",
      "findings": [],
      "details": [
        "Source belongs to recognized official ecosystem (TIER_2_OFFICIAL_ECOSYSTEM)",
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
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-29T09:41:49.817Z"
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
  "auth_token": "e058238c7afa7d7b34e72be0a4c95e5aac80d8aa360473afb549be94463db4f6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
