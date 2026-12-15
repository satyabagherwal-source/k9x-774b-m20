# Candidate Directive: [CD-LAFC] Substring Lookahead Complexity Guard Rule

<!-- PROVENANCE_START
{
  "source_repository": "vespa-engine/vespa",
  "source_url": "https://github.com/vespa-engine/vespa",
  "source_version": "2158bdfb",
  "license": "Apache-2.0",
  "timestamp": "2026-12-15T08:20:02.952Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-vespa-engine-vespa",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [vespa-engine/vespa](https://github.com/vespa-engine/vespa) (Revision: `2158bdfb`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-15T08:20:02.952Z`  
> **Learning ID**: `learn-github-vespa-engine-vespa`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-15T08:20:02.952Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797322802952",
    "title": "Substring Lookahead Complexity Guard Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "vespa-engine/vespa",
    "source_uri": "https://github.com/vespa-engine/vespa",
    "source_version": "HEAD",
    "content_hash": "43e339e99355b11fe16f07a914d8d6de53bbb8aeab210f7de4beca4e2afaf3f3"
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
        "Harvested/verified timestamp recorded: 2026-12-15T08:20:02.952Z"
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
  "auth_token": "5241f805a6857b2a278ef24007046879d81f95fa28b8635a2c8232d33a6da594"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
