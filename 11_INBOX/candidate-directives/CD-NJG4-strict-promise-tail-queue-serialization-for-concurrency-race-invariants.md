# Candidate Directive: [CD-NJG4] Strict Promise-Tail Queue Serialization for Concurrency Race Invariants

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "a430ab4e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:06:29.812Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `a430ab4e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:06:29.812Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Asynchronous methods that mutate shared instance state or dispatch interdependent network calls to an external stateful server MUST serialize their execution per instance using an unbroken Promise-tail chain stored in a `WeakMap<This, Promise<void>>`. Decorators or wrappers MUST catch and suppress rejections inside the tail link while returning the original unsettled promise to the caller, preventing pipeline stalls on individual errors.

**WHY**:
When LLMs or concurrent microtasks invoke tool methods or mutate declarative world models in parallel, concurrent HTTP/RPC requests arrive out-of-order at the target server due to non-deterministic connection socket pooling in runtimes like Node.js or Tokio. A naive mutex or lock that releases on exception without chaining causes unhandled rejections or deadlocks. Appending tasks to a persistent promise tail guarantees that:
- Call $N+1$ never executes before Call $N$ settles.
- Failure of Call $N$ does not abort Call $N+1$ (the tail catches the error and converts it to `undefined`).
- Memory is automatically reclaimed when the host instance is garbage-collected (via `WeakMap`).

**WHEN TO APPLY**:
Apply in any agent conductor, tool invocation runner, declarative state mutator, or distributed client library where calls must execute in FIFO order without concurrent thread overlap on a per-entity boundary.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import type { ClassMethodDecoratorContext } from "node:module";

type AsyncMethod<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Promise<Return>;

export function serialized<This extends object, Args extends unknown[], Return>(
  method: AsyncMethod<This, Args, Return>,
  _context: ClassMethodDecoratorContext<This, AsyncMethod<This, Args, Return>>,
): AsyncMethod<This, Args, Return> {
  const tails = new WeakMap<This, Promise<void>>();

  return function (this: This, ...args: Args): Promise<Return> {
    // 1. Fetch current tail or start with resolved promise
    const previous: Promise<void> = tails.get(this) ?? Promise.resolve();

    // 2. Schedule current method execution strictly after the previous completes
    const result: Promise<Return> = previous.then(() => method.apply(this, args));

    // 3. Update the tail: must catch both rejections and fulfillments to keep chain unbroken
    tails.set(
      this,
      result.then(
        () => undefined,
        () => undefined,
      ),
    );

    // 4. Return raw result promise to caller so caller can observe genuine value or error
    return result;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Flag-based lock or unbounded Promise.all
let isLocked = false;
async function badDispatch(data: unknown) {
  if (isLocked) {
    throw new Error("Busy"); // Drops concurrent calls or induces caller-side retry storm
  }
  isLocked = true;
  try {
    await fetch("https://api.internal/state", { method: "POST", body: JSON.stringify(data) });
  } finally {
    isLocked = false; // TOCTOU race: microtasks interleaved between release and next acquisition
  }
}
```

**VERIFICATION METHOD**:
Implement a property test firing 50 concurrent async calls with randomized delays on an instance incrementing a non-atomic counter. Assert that:
1. Sequential execution index matches arrival index ($i == 0, 1, 2, \dots$).
2. An intentional failure on index 12 does not halt execution of index 13 through 49.
3. Heap inspection confirms the `WeakMap` drops the entries once the target instance reference is dereferenced.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:06:29.809Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189589809",
    "title": "Strict Promise-Tail Queue Serialization for Concurrency Race Invariants",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "3187f8442630bb15b48e3572fe4d78a43771e4c80b5299d58db64b157e350c1e"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:06:29.809Z"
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
  "auth_token": "9269c14ac756a76dd7aa611b4d7f14b79dad8d92dc720394368b02cf681b2e13"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
