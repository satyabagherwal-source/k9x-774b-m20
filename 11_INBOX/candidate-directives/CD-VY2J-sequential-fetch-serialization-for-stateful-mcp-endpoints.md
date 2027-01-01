# Candidate Directive: [CD-VY2J] Sequential Fetch Serialization for Stateful MCP Endpoints

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T10:06:42.790Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T10:06:42.790Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**: When an agent orchestrator communicates with a single-tenant or stateful local Model Context Protocol (MCP) server or workbench HTTP endpoint, outgoing HTTP requests MUST NOT be dispatched concurrently over pipelined sockets; requests to that specific endpoint MUST be chained sequentially through a serialized microtask promise queue, while allowing all non-target URLs to bypass without serialization.

**WHY**: Modern runtimes (Node.js `undici`, Bun `fetch`, Go `net/http`) multiplex concurrent HTTP/1.1 and HTTP/2 requests across connection pools. When an LLM generates parallel tool calls (e.g., executing Nucleoid graph declarations simultaneously), concurrent socket dispatch induces non-deterministic Time-Of-Check to Time-Of-Use (TOCTOU) race conditions in the underlying logic engine. If declaration $B$ depends on declaration $A$ executing first, pipelined dispatch out-of-order arrival crashes the reactive engine or evaluates invalid transitive states.

**WHEN TO APPLY**: In all AI agent conductor runtimes, MCP clients, and local worker harnesses dispatching tool mutations over HTTP/JSON-RPC to local symbolic state machines or deterministic logic runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Wraps global fetch to serialize calls targeting `targetAddress` sequentially.
 * Retains high-concurrency throughput for external APIs while preventing
 * reordering of mutations on the stateful local engine.
 */
export function createSerializedFetch(targetAddress: string | undefined): typeof fetch {
  let pipelineTail: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const requestUrl: string = input instanceof Request ? input.url : String(input);

    // Bypass serialization for external requests
    if (!targetAddress || !requestUrl.startsWith(targetAddress)) {
      return fetch(input, init);
    }

    // Sequence target requests sequentially through the promise chain
    const scheduledResponse: Promise<Response> = pipelineTail.then(() => fetch(input, init));
    // Catch errors on the tail so a failed upstream request does not halt subsequent operations
    pipelineTail = scheduledResponse.catch(() => undefined);

    return scheduledResponse;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct Promise.all execution over stateful agent tools
async function executeToolCallsUnsafe(calls: ToolCall[]): Promise<ToolResult[]> {
  // CRITICAL FAILURE: Node/Bun connection pool dispatches requests concurrently.
  // Tool 2 (mutate) can arrive before Tool 1 (initialize), corrupting the graph state.
  return Promise.all(calls.map(call => fetch("http://127.0.0.1:3000/mcp", {
    method: "POST",
    body: JSON.stringify(call)
  }).then(r => r.json())));
}
```

**VERIFICATION METHOD**:
Implement a concurrent integration test asserting execution order. Dispatch 50 simulated tool mutations with ascending integer IDs via `Promise.all` through the serialized fetch wrapper to an echo mock endpoint that records arrival order. Assert `receivedOrder == [0, 1, 2, ..., 49]`.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:06:43.002Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798798003002",
    "title": "Sequential Fetch Serialization for Stateful MCP Endpoints",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a84c0c359340e747258e7f56e9e3882d899ada35904de20a6891c85bb7a92dcf"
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
      "status": "WARN",
      "score": 0.5,
      "is_generic_pattern": false,
      "has_local_paths": true,
      "findings": [
        "LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path"
      ],
      "details": [
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T10:06:43.003Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "190636b378ee347e7bf95554c11d54195d5c494f54323cb07ea83b5ed4b3e920"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
