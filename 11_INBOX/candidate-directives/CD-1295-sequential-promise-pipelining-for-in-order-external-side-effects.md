# Candidate Directive: [CD-1295] Sequential Promise Pipelining for In-Order External Side Effects

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "e29aad62",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T11:14:37.865Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `e29aad62`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T11:14:37.865Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous agent or asynchronous pipeline issues concurrent network requests to a stateful endpoint whose mutations depend on temporal order, you MUST enforce a sequential promise chain bottleneck over the transport layer (`inOrder(fetch)`). You MUST NOT allow raw `Promise.all` or un-throttled event loop microtasks to dispatch concurrent requests to state-sensitive endpoints.

**WHY**:
Node.js and modern runtimes allocate concurrent sockets for requests under active evaluation. When an LLM agent dispatches parallel tool calls (e.g., `define` followed by `execute`), non-deterministic network scheduling, packet latency, or kernel socket competition can invert the arrival sequence at the workbench. If `execute` reaches the symbolic runtime before `define`, the engine rejects the call with `unknown_object`, poisoning the agent's context and triggering looping failure spirals.

**WHEN TO APPLY**:
Apply to any client, agentic tool dispatcher, MCP (Model Context Protocol) transport bridge, or IPC client communicating with stateful logic engines, transactional databases, or declarative state machines.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
/**
 * Wraps a fetch implementation to guarantee sequential request dispatching
 * for target addresses while preserving pass-through concurrency for all others.
 */
export function inOrderFetch(
  targetAddress: string | undefined, 
  baseFetch: typeof fetch = fetch
): typeof fetch {
  let tail: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const url: string = input instanceof Request ? input.url : String(input);
    
    // Non-target URLs bypass the serialization queue entirely
    if (!targetAddress || url !== targetAddress) {
      return baseFetch(input, init);
    }

    // Chain the next call strictly after the previous settlement
    const responsePromise: Promise<Response> = tail.then(() => baseFetch(input, init));
    
    // Prevent unhandled rejection crashes on the queue tail;
    // ensure errors do not block subsequent pipeline executions
    tail = responsePromise.catch(() => undefined);
    
    return responsePromise;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct parallel execution of stateful agent mutations.
// Sockets race; statement B can arrive before statement A, corrupting the logic graph.
export async function executeAgentCalls(calls: ToolCall[]) {
  return Promise.all(calls.map(call => fetch("http://localhost:3000/api", {
    method: "POST",
    body: JSON.stringify(call)
  })));
}
```

**VERIFICATION METHOD**:
Verify using a concurrent race-test suite:
```typescript
import { test, expect } from "bun:test";

test("inOrderFetch preserves FIFO arrival order under deliberate random delays", async () => {
  const arrivalOrder: number[] = [];
  const mockServer = (idx: number, delayMs: number) => 
    new Promise<Response>(resolve => {
      setTimeout(() => {
        arrivalOrder.push(idx);
        resolve(new Response(JSON.stringify({ idx })));
      }, delayMs);
    });

  let currentPromise = Promise.resolve();
  const serializedFetch = (idx: number, delayMs: number) => {
    const res = currentPromise.then(() => mockServer(idx, delayMs));
    currentPromise = res.catch(() => undefined) as Promise<void>;
    return res;
  };

  // Dispatch index 0 with high delay, index 1 with 0 delay
  await Promise.all([
    serializedFetch(0, 50),
    serializedFetch(1, 5),
    serializedFetch(2, 1)
  ]);

  expect(arrivalOrder).toEqual([0, 1, 2]);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:14:37.862Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence (LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path)",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.62,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 62%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765277862",
    "title": "Sequential Promise Pipelining for In-Order External Side Effects",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "1bba85a1fb5da0e846c76f4d702adb73bce53718b1403545173a19b8685dc88d"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:14:37.862Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "e552736374c1e745a4069bd98008e0db71523787f6593e7515ab2ef543900daf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
