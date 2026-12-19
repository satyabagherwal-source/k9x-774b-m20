# Candidate Directive: [CD-YA17] casting an OPEN_STRUCT key for rows without the key

<!-- PROVENANCE_START
{
  "source_repository": "apache/pinot",
  "source_url": "https://github.com/apache/pinot",
  "source_version": "cfc3152c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T07:12:51.019Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-apache-pinot",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [apache/pinot](https://github.com/apache/pinot) (Revision: `cfc3152c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T07:12:51.019Z`  
> **Learning ID**: `learn-github-apache-pinot`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `pinot-core/src/main/java/org/apache/pinot/core/common/DataBlockCache.java`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in apache/pinot. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `ff9de9ea`: casting an OPEN_STRUCT key for rows without the key. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Java data structures, boundary deserialization, API parsing, or resource lifecycles matching `pinot-core/src/main/java/org/apache/pinot/core/common/DataBlockCache.java`.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Verified production-grade fix pattern:
      try {
        _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.INT, column);
        throw e;
      }
      try {
        _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.LONG, column);
        throw e;
      }
      try {
        _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.FLOAT, column);
        throw e;
      }
      try {
        _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.DOUBLE, column);
        throw e;
      }
      try {
        _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
      } catch (RuntimeException e) {
        unmarkLoaded(FieldSpec.DataType.BIG_DECIMAL, column);
        throw e;
      }
      try {
        _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
      } catch (RuntimeException e) {
        unmarkLoaded(
```

**NEGATIVE CONSTRAINT**:
```java
// Induced defect failure mode:
      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      _dataFetcher.fetchFloatValues(column, _docIds, _length, floatValues);
      _dataFetcher.fetchDoubleValues(column, _docIds, _length, doubleValues);
      _dataFetcher.fetchBigDecimalValues(column, _docIds, _length, bigDecimalValues);
      _dataFetcher.fetchStringValues(column, _docIds, _length, stringValues);
      _dataFetcher.fetchBytesValues(column, _docIds, _length, bytesValues);
      _dataFetcher.fetchIntValues(column, _docIds, _length, intValues);
      _dataFetcher.fetchLongValues(column, _docIds, _length, longValues);
      _dataFetcher.fetchFloatValues(col
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `ff9de9ea` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T07:12:51.017Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.71,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 71%). Source=PASS (TIER_2_OFFICIAL_ECOSYSTEM), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797664371017",
    "title": "casting an OPEN_STRUCT key for rows without the key",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache/pinot",
    "source_uri": "https://github.com/apache/pinot",
    "source_version": "HEAD",
    "content_hash": "41b9d49f2eb99998003921d39c64d5688481cdee9752551ef47b37dd73925383"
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
        "Harvested/verified timestamp recorded: 2026-12-19T07:12:51.017Z"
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
  "auth_token": "cf4c349d45c87390bb2cff1a3c02511148fd16c841d76a6154fbec821d5466a3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
