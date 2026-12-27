# Candidate Directive: [CD-7GB1] Microtask-Chained Promise Serializer for HTTP/IPC Gateways

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:57:19.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:57:19.504Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an agent or client runtime communicates with an order-sensitive backend (such as an MCP Workbench or transaction state-machine) over concurrent asynchronous channels, you MUST funnel outgoing HTTP requests through a serializing promise chain that catches rejections internally (`last = response.catch(() => undefined)`). You MUST NOT allow concurrent HTTP connections to race on network sockets.

**WHY**:
Node.js `fetch` creates a separate TCP/TLS socket or multiplexes HTTP/2 streams concurrently without ordering guarantees. When an LLM generates simultaneous tool calls (e.g., creating an object, modifying its property, and querying validation), out-of-order arrival crashes the remote logic state. If the promise chain fails to swallow rejections in the link tail (`last`), a single network failure breaks the entire chain, causing all subsequent valid requests to hang or reject instantly.

**WHEN TO APPLY**:
Apply in all worker threads, MCP transport adapters, agent conductor loops, and transactional API gateways interfacing with stateful backend endpoints.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/conductor/opencode-worker.ts
/**
 * A `fetch` that sends requests to target address in strict sequential order.
 * Ensures concurrent requests arrive at the workbench in absolute FIFO sequence.
 */
export function createSerialFetch(targetAddress: string | undefined): typeof fetch {
  let lastRequest: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const url: string = input instanceof Request ? input.url : String(input);
    
    // Non-target URLs bypass serialization to prevent head-of-line blocking
    if (!targetAddress || url !== targetAddress) {
      return fetch(input, init);
    }

    // Sequence the request onto the tail of the preceding execution
    const currentResponse: Promise<Response> = lastRequest.then(() => fetch(input, init));
    
    // CRITICAL: Catch errors so subsequent queued requests still execute
    lastRequest = currentResponse.catch(() => undefined);
    
    return currentResponse;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Concurrent socket race and broken chain cascade
let badChain: Promise<any> = Promise.resolve();

function brokenSerialFetch(url: string, init?: RequestInit) {
  // CRITICAL BUG: If fetch fails, badChain rejects permanently!
  // All future calls queued via .then() will immediately fail with unhandled rejection.
  badChain = badChain.then(() => fetch(url, init));
  return badChain;
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:57:19.692Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361839692",
    "title": "Microtask-Chained Promise Serializer for HTTP/IPC Gateways",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3ece75d2c2c4a983da43b22b8e2c7c20db7a9a5d23d1234fd55d34e0050648f8"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:57:19.692Z"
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
  "auth_token": "3453e27f3ee4ff1bd22a694be4c72825a816b4bb7bbfae8f42da570dac46e2d7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
