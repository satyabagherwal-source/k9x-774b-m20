# Candidate Directive: [CD-6H6G] Microtask-Chained Promise Serializer for HTTP/IPC Gateways

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "fe06cb46",
  "license": "Apache-2.0",
  "timestamp": "2026-12-27T08:56:34.168Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `fe06cb46`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-27T08:56:34.168Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**VERIFICATION METHOD**:
Execute an asynchronous concurrency race test:
```typescript
import { expect, test, vi } from "vitest";

test("createSerialFetch maintains FIFO order across concurrent calls", async () => {
  const callOrder: number[] = [];
  const mockFetch = vi.fn(async (url: string, init?: RequestInit) => {
    const id = Number(init?.body);
    // Simulate variable network latency: call 1 is slow, call 2 is fast
    await new Promise((resolve) => setTimeout(resolve, id === 1 ? 50 : 5));
    callOrder.push(id);
    if (id === 1) throw new Error("Network transient glitch");
    return new Response("ok");
  });

  vi.stubGlobal("fetch", mockFetch);
  const serialFetch = createSerialFetch("http://backend/mcp");

  // Dispatch concurrently
  const req1 = serialFetch("http://backend/mcp", { body: "1" }).catch((e) => e);
  const req2 = serialFetch("http://backend/mcp", { body: "2" });

  await Promise.all([req1, req2]);

  // Request 1 must have run before Request 2 despite failing
  expect(callOrder).toEqual([1, 2]);
  expect((await req2).status).toBe(200);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:56:34.167Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361794167",
    "title": "Microtask-Chained Promise Serializer for HTTP/IPC Gateways",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "b4d2d082d91146890bee9fde02a747253bc31f03d8515b4958426646feb16cf1"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:56:34.167Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "a228d53a81cec729b59e298971e57a1c4182625d1c78a52a54f4b4e3aa805f07"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
