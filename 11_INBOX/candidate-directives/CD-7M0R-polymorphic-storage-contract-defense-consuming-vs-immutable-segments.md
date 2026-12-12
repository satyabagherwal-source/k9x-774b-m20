# Candidate Directive: [CD-7M0R] Polymorphic Storage Contract Defense (Consuming vs Immutable Segments)

<!-- PROVENANCE_START
{
  "source_repository": "apache-pinot-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T11:34:21.040Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-apache-pinot-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache-pinot-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T11:34:21.040Z`  
> **Learning ID**: `LEARN-EVO-apache-pinot-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:34:21.242Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075261242",
    "title": "Polymorphic Storage Contract Defense (Consuming vs Immutable Segments)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-pinot-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5903ef4749642103ef9d6e470056b9e6bd018c5c4c162e81c8e05ac453e610e6"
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:34:21.242Z"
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
  "auth_token": "a21c58ec18a3a4db61f609d7d846172af569528f4393dab17871060e131be8dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
