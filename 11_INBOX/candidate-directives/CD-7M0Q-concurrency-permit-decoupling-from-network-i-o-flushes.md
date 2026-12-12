# Candidate Directive: [CD-7M0Q] Concurrency-Permit Decoupling from Network I/O Flushes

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing bounded batching or rolling concurrency throttles around server-to-client HTTP/RPC communication, you MUST release active task counters or concurrency permits in the synchronous execution boundary *prior* to or *strictly alongside* network flush barriers. Specifically, you MUST NEVER leave an active counter decremented *after* network write completion if that response write triggers an asynchronous client follow-up request.

**WHY**:
In asynchronous and event-driven architectures, completing the network write (`writeJson(exchange, response)`) hands data back to the client TCP stack immediately. If the client initiates a chained batch request upon receiving the first byte chunk while the server's worker thread is still blocked inside or trailing after the socket flush, the concurrency gauge (`activeRequests.get()`) registers the new request *before* the completed request decrements its counter. This causes artificial concurrency spikes, false-positive rate-limit errors (HTTP 429), or flaky pipeline test assertions.

**WHEN TO APPLY**:
Apply to any client-server RPC handler, HTTP servlet, rate-limiting gate, or concurrency harness tracking active in-flight requests (Java, Go, Rust, TypeScript).

**VERIFIED IMPLEMENTATION PATTERN**:
```java
// Production-grade pattern from TableMetadataReaderCompressionTest.java
ServerCompressionStatsResponse response;
try {
  TableSegments requested = JsonUtils.stringToObject(
      new String(exchange.getRequestBody().readAllBytes(), StandardCharsets.UTF_8), 
      TableSegments.class);
  
  // Execute heavy resource computation inside bounded concurrency window
  response = computeCompressionStats(requested);
} catch (InterruptedException e) {
  Thread.currentThread().interrupt();
  throw new IOException("Interrupted while executing bounded compute wave", e);
} finally {
  // CRITICAL INVARIANT: Stop counting this active request BEFORE its response 
  // lets the remote client start the next chained request!
  activeRequests.decrementAndGet();
}

// Network flush occurs AFTER decrementing the concurrency accounting gauge
writeJson(exchange, response);
```

**NEGATIVE CONSTRAINT**:
```java
// ANTI-PATTERN: Network write inside or before finally decrement
try {
  computeAndProcess(exchange);
  // DEADLY: Client sees response immediately and fires request #2 
  // while activeRequests is still incremented on this thread!
  writeJson(exchange, response); 
} finally {
  activeRequests.decrementAndGet(); // LATE DECREMENT: Causes race condition in concurrency trackers
}
```

**VERIFICATION METHOD**:
Run high-concurrency rolling client tests measuring maximum active requests using atomic accumulators:
```java

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T11:34:21.240Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797075261240",
    "title": "Concurrency-Permit Decoupling from Network I/O Flushes",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "apache-pinot-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7d57fbc750545612ef342da6b17e506ac7f04db834a9dcac777a396b9ddb60bd"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-12T11:34:21.241Z"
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
  "auth_token": "4e2f39b55d78f7d8fab6d3bc987e766cbcc867d9a89d998de716847d18b82bba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
