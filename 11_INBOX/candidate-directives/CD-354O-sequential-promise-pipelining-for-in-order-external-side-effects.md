# Candidate Directive: [CD-354O] Sequential Promise Pipelining for In-Order External Side Effects

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T11:16:14.694Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T11:16:14.694Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:16:14.904Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records; LOCAL_MACHINE_PATH_DETECTED: Contains local workstation or hardcoded developer path",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=WARN, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765374904",
    "title": "Sequential Promise Pipelining for In-Order External Side Effects",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "32afdbdd847bd6011d0e72d76d4ed9fb7734c734d779abcdecbc6a61edc50ab1"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:16:14.904Z"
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
  "auth_token": "45a75f201893dc4f7a88b3c3d771b1774863c632aadc1a552e5c12d60136d24c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
