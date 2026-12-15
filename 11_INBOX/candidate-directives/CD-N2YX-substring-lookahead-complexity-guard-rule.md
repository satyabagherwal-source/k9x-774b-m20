# Candidate Directive: [CD-N2YX] Substring Lookahead Complexity Guard Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine-vespa-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-15T08:21:26.424Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-vespa-engine-vespa-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine-vespa-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-15T08:21:26.424Z`  
> **Learning ID**: `LEARN-EVO-vespa-engine-vespa-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Structural type and dimension discrimination inside performance-critical parsers MUST be executed in $O(1)$ constant time using local pointer/index lookahead, and MUST NOT perform linear lookahead scans (`indexOf`, regex matches, or deep forward scans) over arbitrary-length value payloads.

**WHY**:
Running linear scans (e.g. searching for inner brackets `indexOf('[', start + 1)`) inside element parsers shifts parsing algorithmic complexity from $O(N)$ to $O(N \cdot M)$ or $O(N^2)$, where $M$ is the subspace size. On multi-gigabyte tensor ingestion streams or massive sparse/dense hybrid matrices, this triggers microtask starvation, thread pool congestion, and parser timeouts.

**WHEN TO APPLY**:
Tensor parsers, JSON/CBOR zero-copy parsers, query tree analyzers, serialization/deserialization layers handling deeply nested arrays or dense vectors.

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade O(1) bracket inspection from TensorParser.java
private boolean hasInnerStructure() {
    // Pre-condition: Current token MUST start at opening bracket
    if (position >= string.length() || string.charAt(position) != '[') {
        return false;
    }
    int next = position + 1;
    // Fast-skip whitespace in O(w) where w is small whitespace count
    while (next < string.length() && Character.isWhitespace(string.charAt(next))) {
        next++;
    }
    // Check if subsequent non-whitespace token immediately continues nesting
    return next < string.length() && string.charAt(next) == '[';
}
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Arbitrary O(N) linear scan across entire remaining subspace string
private static boolean hasInnerStructureDegenerate(String valueString, int start) {
    int first = start;
    while (first < valueString.length() && valueString.charAt(first) <= ' ')
        first++;
    // Scans entire string forward looking for '[' and ']'
    int firstLeftBracket = valueString.indexOf('[', first + 1);
    return firstLeftBracket >= 0 && firstLeftBracket < valueString.indexOf(']', first + 1);
}
```

**VERIFICATION METHOD**:
Benchmark parsing performance against an adversarial nested tensor input containing a flat vector of $10^6$ elements. Verify execution time scales strictly linearly ($O(N)$) without quadratic degradation.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-15T08:21:26.601Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322886601",
    "title": "Substring Lookahead Complexity Guard Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine-vespa-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "43e339e99355b11fe16f07a914d8d6de53bbb8aeab210f7de4beca4e2afaf3f3"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:21:26.601Z"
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
  "auth_token": "8a9fbd9d1ec2e8fa55561865ccca7ed1c26e478c069f4478a7fed67f11893537"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
