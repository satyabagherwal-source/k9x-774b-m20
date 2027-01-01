# Candidate Directive: [CD-QM14] line_interpolate_points OOM for tiny fractions

<!-- PROVENANCE_START
{
  "source_repository": "trinodb/trino",
  "source_url": "https://github.com/trinodb/trino",
  "source_version": "ebea049f",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T00:42:41.800Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-trinodb-trino",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [trinodb/trino](https://github.com/trinodb/trino) (Revision: `ebea049f`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T00:42:41.800Z`  
> **Learning ID**: `learn-github-trinodb-trino`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `plugin/trino-geospatial/src/main/java/io/trino/plugin/geospatial/GeoFunctions.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in trinodb/trino. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `24c92574`: line_interpolate_points OOM for tiny fractions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `plugin/trino-geospatial/src/main/java/io/trino/plugin/geospatial/GeoFunctions.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
    // A block holds less than 2^31 bytes, and a serialized point takes up to 33 bytes (3D with SRID)
    private static final int MAX_INTERPOLATED_POINTS = 65_000_000;

        LineString lineString = validateLineInterpolation(geometry, distanceFraction);
        if (distanceFraction == 0) {
            return withSrid(lineString.getStartPoint(), geometry.getSRID());
        }
        if (distanceFraction == 1) {
            return withSrid(lineString.getEndPoint(), geometry.getSRID());
        }

        return interpolatePoint(new LengthIndexedLine(lineString), distanceFraction * lineString.getLength(), geometry.getSRID());
        LineString lineString = validateLineInterpolation(geometry, fractionStep);
        if (fractionStep == 0 || fractionStep == 1) {
            BlockBuilder blockBuilder = GEOMETRY.createBlockBuilder(null, 1);
            GEOMETRY.writeObject(blockBuilder, lineInterpolatePoint(geometry, fractionStep));
            return blockBuilder.build();
        double pointCount = Math.floor(1 / fractionStep);
        if (pointCount > MAX_INTERPOLATED_POINTS) {
            throw new TrinoException(INVALID_FUNCTION_ARGUMENT, "fraction is too small: the number of poi
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
        List<Point> interpolatedPoints = interpolatePoints(geometry, distanceFraction, false);
        return interpolatedPoints.getFirst();
        List<Point> interpolatedPoints = interpolatePoints(geometry, fractionStep, true);
        BlockBuilder blockBuilder = GEOMETRY.createBlockBuilder(null, interpolatedPoints.size());
        for (Point point : interpolatedPoints) {
            GEOMETRY.writeObject(blockBuilder, point);
        return blockBuilder.build();
    }
    private static List<Point> interpolatePoints(Geometry geometry, double fractionStep, boolean repeated)
    {
        validateType("line_interpolate_point", geometry, EnumSet.of(LINE_STRING));
        if (fractionStep < 0 || fractionStep > 1) {
            throw new TrinoException(INVALID_FUNCTION_ARGUMENT, "fraction must be between 0 and 1");
        LineString lineString = (LineString) geometry;

        if (fractionStep == 0) {
            return ImmutableList.of(withSrid(lineString.getStartPoint(), geometry.getSRID()));
        }
        if (fractionStep == 1) {
            return ImmutableList.of(withSrid(lineString.getEndPoint(), geometry.getSRID()));
        }

        int pointCount = repeated ? (int) Ma
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `24c92574` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T00:42:41.797Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798764161797",
    "title": "line_interpolate_points OOM for tiny fractions",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "trinodb/trino",
    "source_uri": "https://github.com/trinodb/trino",
    "source_version": "HEAD",
    "content_hash": "5665446c9e9200640f87205505acf58416047709448429aa22ced34a507b79f8"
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
        "Harvested/verified timestamp recorded: 2027-01-01T00:42:41.797Z"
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
  "auth_token": "228abc35750fe26ad4812b2f438da645ef51c10b0fa5427803fc54d58c1b7506"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
