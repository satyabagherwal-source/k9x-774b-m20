# Candidate Directive: [CD-4ROW] In-Order Transport Serialization for Concurrent Asynchronous Requests

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "68ec5dcf",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T08:46:15.344Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `68ec5dcf`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T08:46:15.344Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When multiplexing concurrent asynchronous operations against a shared, stateful backend or RPC endpoint that assumes single-turn sequencing, the consumer MUST NOT rely on default network socket pipelining. The client MUST enforce a serial promise-chain queue (`last = last.then(...)`) to prevent out-of-order state mutations while preserving full interface compatibility.

**WHY**:
HTTP clients (such as Node.js `fetch` or browser connection pools) open parallel TCP connections for concurrent requests. When an LLM agent produces parallel tool-call outputs within a single turn, issuing unordered `fetch` calls produces Time-of-Check to Time-of-Use (TOCTOU) races on the workbench state. Requests arrive out of order, corrupting object definitions, misallocating IDs, or evaluating rules on partially synthesized world states.

**WHEN TO APPLY**:
- Agentic tool conductors interfacing with stateful HTTP/MCP servers.
- REST/JSON-RPC adapters where the server lacks transactional optimistic locking.
- Node.js environments dispatching batched tool completions.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified pattern extracted from arc/agentic/src/conductor/opencode-worker.ts
export function createInOrderFetch(address: string | undefined): typeof fetch {
  let pipeline: Promise<unknown> = Promise.resolve();

  return (input: RequestInfo | URL, init?: RequestInit): Promise<Response> => {
    const targetUrl: string = input instanceof Request ? input.url : String(input);

    // Bypass queue for non-stateful or unrelated addresses
    if (address === undefined || targetUrl !== address) {
      return fetch(input, init);
    }

    // Chain the invocation onto the existing promise pipeline
    const chainedResponse: Promise<Response> = pipeline.then(() => fetch(input, init));

    // Ensure failures do not permanently stall the pipeline; swallow error into pipeline state
    pipeline = chainedResponse.catch(() => undefined);

    return chainedResponse;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct dispatch permits socket concurrency races
export function createUnsafeFetch(): typeof fetch {
  return async (input, init) => {
    // BUG: Multiple concurrent requests fire in parallel sockets. 
    // Server receives Step N+1 before Step N completes, causing invariant failure.
    return fetch(input, init);
  };
}
```

**VERIFICATION METHOD**:
Verify using an automated concurrent ordering harness:
```typescript
import { strict as assert } from "node:assert";

async function verifyInOrderDispatch() {
  const log: number[] = [];
  const fakeServer = (id: number, delayMs: number) => 
    new Promise<void>((resolve) => setTimeout(() => { log.push(id); resolve(); }, delayMs));

  let pipeline = Promise.resolve();
  const queue = (id: number, delay: number) => {
    const res = pipeline.then(() => fakeServer(id, delay));
    pipeline = res.catch(() => undefined);
    return res;
  };

  // Launch fast request 2 after slow request 1
  await Promise.all([queue(1, 50), queue(2, 10)]);
  assert.deepStrictEqual(log, [1, 2], "FATAL: Queue violated in-order execution sequence");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:15.342Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620375342",
    "title": "In-Order Transport Serialization for Concurrent Asynchronous Requests",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "c6f13c6afbcacdfae91aeaf170ebc88d9cb200b9cbe04648461bf36cb5f966bf"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:15.343Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f0672c7404774a7091f8a02b7fc3f516785142ecdefee58b89a996610a1391bc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
