# Candidate Directive: [CD-0JKC] In-Order Serialized Promise Chaining via WeakMap Queues

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "f40e87d5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T09:50:14.796Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `f40e87d5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T09:50:14.796Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Any asynchronous host, client, or worker dispatching concurrent async requests to a single-threaded, stateful, or strictly sequence-dependent external interface MUST queue calls through a promise tail sequence indexed by target instance identity in a `WeakMap`.

**WHY**:
Uncoordinated `Promise.all` or concurrent async invocations to a shared stateful resource (such as an MCP server, CLI standard input, or HTTP pipe) result in non-deterministic message interleaving, out-of-order state mutations, and Time-of-Check to Time-of-Use (TOCTOU) race conditions. Utilizing instance-scoped promise queues ensures FIFO execution without keeping instances alive past their GC lifecycle.

**WHEN TO APPLY**:
- Node.js / TypeScript worker threads and agent conductors interfacing with stateful tools.
- HTTP or WebSocket clients communicating with backend endpoints that require monotonic request processing.
- Mutex-less concurrent architectures where async method executions on a given object instance must be serialized.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified from arc/src/core/decorators/serialized.ts
import type { ClassMethodDecoratorContext } from "node:module";

export type AsyncMethod<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Promise<Return>;

export function serialized<This extends object, Args extends unknown[], Return>(
  method: AsyncMethod<This, Args, Return>,
  _context: ClassMethodDecoratorContext<This, AsyncMethod<This, Args, Return>>,
): AsyncMethod<This, Args, Return> {
  const tails = new WeakMap<This, Promise<void>>();

  return function (this: This, ...args: Args): Promise<Return> {
    // Acquire the current queue tail, defaulting to an immediately resolved promise
    const previous: Promise<void> = tails.get(this) ?? Promise.resolve();
    
    // Execute the target method ONLY after previous resolves or rejects
    const result: Promise<Return> = previous.then(() =>
      method.apply(this, args),
    );
    
    // Update the tail to settle regardless of outcome to avoid queue deadlocks
    tails.set(
      this,
      result.then(
        () => undefined,
        () => undefined,
      ),
    );
    
    return result;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct invocation allowing concurrent promises to race on shared instance state
export class SessionHost {
  private state = 0;
  async dispatch(action: string) {
    // RACE HAZARD: If dispatch is invoked twice rapidly, state mutations
    // and network packets interleave arbitrarily.
    await sendNetworkPacket(action);
    this.state += 1;
  }
}
```

**VERIFICATION METHOD**:
Execute 100 concurrent asynchronous invocations against an instance instrumented with synthetic jitter (`setTimeout(Math.random() * 50)`); verify that executions complete strictly in FIFO registration order and that memory profiles release the instance when outer references drop.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:50:14.795Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797760214795",
    "title": "In-Order Serialized Promise Chaining via WeakMap Queues",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "2f4cbf5b92cec14df1168d5b09cdfff6e8694168559bae2fac457eedf01072d2"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:50:14.795Z"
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
  "auth_token": "a81c3211058f327f4ec42e2e6c4d67cb61ac9ed3dadb3cc73b1d4fb55c1fde9e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
