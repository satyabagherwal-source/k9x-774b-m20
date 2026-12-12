# Candidate Directive: [CD-4919] Polymorphic Storage Contract Defense (Consuming vs Immutable Segments)

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "d5df0951",
  "license": "Apache-2.0",
  "timestamp": "2026-12-12T11:31:44.445Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `d5df0951`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-12T11:31:44.445Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Code operating across heterogeneous storage abstractions (such as streaming mutable ingestion buffers vs optimized immutable files) MUST NOT assume that all implementations implement optional columnar metadata traits. Methods querying segment metadata limits (e.g., column max/min values, dictionary cardinality) MUST enforce strict type boundaries and handle empty or non-persisted metadata structures without throwing `NullPointerException`.

**WHY**:
In real-time OLAP engines, consuming segments (in-flight rows) do not have sealed column metadata dictionaries or pre-calculated min/max range bounds. Similarly, an `EmptyIndexSegment` contains schema information but null metadata values. Calling `.getColumnMetadataFor(col).getMaxValue().doubleValue()` blindly without type checking crashes partition managers, terminates segment offloading tasks, and blocks table droppings or partition rebalancing.

**WHEN TO APPLY**:
Any database storage subsystem dealing with in-memory appenders, offloaded segment partitions, or tombstoned storage blocks (Java, C++, Rust).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production pattern from BasePartitionUpsertMetadataManager.java
protected double getMaxComparisonValue(ImmutableSegmentImpl segment) {
  // Enforce type safety at the method signature level: only ImmutableSegmentImpl has persistent column stats
  return _segmentMaxComparisonValues.computeIfAbsent(segment,
      key -> ((Number) key.getSegmentMetadata()
          .getColumnMetadataFor(_comparisonColumns.get(0))
          .getMaxValue()).doubleValue());
}

protected boolean isOutOfMetadataTTL(IndexSegment segment) {
  // Only ImmutableSegmentImpl has a max comparison value to check.
  // Consuming segments hold the latest records of a partition,
  // and empty segments hold zero records; both are strictly within TTL.
  if (_metadataTTL > 0 && segment instanceof ImmutableSegmentImpl immutableSegment) {
    return isOutOfMetadataTTL(getMaxComparisonValue(immutableSegment));
  }
  return false;
}

protected void doReplaceSegment(ImmutableSegment segment, IndexSegment oldSegment) {
  Preconditions.checkArgument(segment instanceof ImmutableSegmentImpl,
      "Got unsupported segment implementation: %s for segment: %s, table: %s", 
      segment.getClass(), segmentName, _tableNameWithType);
  ImmutableSegmentImpl immutableSegment = (ImmutableSegmentImpl) segment;
  // Safe extraction guaranteed
  double maxComparisonValue = isTTLEnabled() ? getMaxComparisonValue(immutableSegment) : TTL_WATERMARK_NOT_SET;
  ...
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Blind cast or unchecked extraction on base interface
protected double getMaxComparisonValue(IndexSegment segment) {
  // Crashes with NullPointerException when segment is EmptyIndexSegment or MutableSegmentImpl!
  return ((Number) segment.getSegmentMetadata()
      .getColumnMetadataFor(_comparisonColumns.get(0))
      .getMaxValue())
      .doubleValue(); 
}
```

**VERIFICATION METHOD**:
Mock test asserting behavior when passing an `EmptyIndexSegment` or `MutableSegmentImpl`:
```java
EmptyIndexSegment emptySegment = new EmptyIndexSegment(emptySegmentMetadata);
assertFalse(manager.isOutOfMetadataTTL(emptySegment));
verify(emptySegmentMetadata, never()).getColumnMetadataFor(anyString());
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:31:44.444Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075104444",
    "title": "Polymorphic Storage Contract Defense (Consuming vs Immutable Segments)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "a1f3122760b5052463b5c4d18da1a0df6ef416e60f39437eb85672d96cc1f441"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:31:44.444Z"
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
  "auth_token": "f8e4df9a406725779af3c030c0d56a13ea8d7d03ca80790c5d02e9616a0023e3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
