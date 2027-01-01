# Candidate Directive: [CD-U2EY] Sequential Fetch Serialization for Stateful MCP Endpoints

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "51311a57",
  "license": "Apache-2.0",
  "timestamp": "2027-01-01T10:05:15.322Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `51311a57`).  
> **License**: Apache-2.0 | **Timestamp**: `2027-01-01T10:05:15.322Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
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

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T10:05:15.320Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798797915320",
    "title": "Sequential Fetch Serialization for Stateful MCP Endpoints",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "11f5e5decac4df13915b5294c1714f89f2726f503133a823cbcd12be2ae8152f"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T10:05:15.320Z"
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
    "Repository-specific scope; not generalized for universal construction",
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "1b04fab9e5aca066ec7d8919e4cf975b89309c2e456625a19d005696e1b14f69"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
