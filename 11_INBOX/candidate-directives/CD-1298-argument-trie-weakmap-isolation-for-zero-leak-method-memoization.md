# Candidate Directive: [CD-1298] Argument-Trie WeakMap Isolation for Zero-Leak Method Memoization

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "e29aad62",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T11:14:37.868Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `e29aad62`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T11:14:37.868Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When memoizing class methods accepting variable-length argument lists, you MUST anchor the memoization root in a `WeakMap<This, TrieNode>` indexed by the class instance, and traverse an argument Trie indexed by argument identity via `Map<unknown, TrieNode>`. You MUST NOT serialize arguments to strings via `JSON.stringify` or use global static maps that prevent garbage collection of instance references.

**WHY**:
Stringifying complex arguments to form memo keys:
1. Causes high heap allocation overhead and CPU cycle burn on high-frequency evaluation paths.
2. Fails silently on circular object graphs (`TypeError: Converting circular structure to JSON`).
3. Produces collision hazards across distinct objects sharing identical structural fields.
4. Using global maps without `WeakMap` ties object life-cycles to the process lifetime, creating catastrophic memory leaks in long-running logic runtimes.

**WHEN TO APPLY**:
Any declarative evaluation engine, reactive dependency tracker, graph node re-evaluator, or performance-critical TypeScript/JavaScript system caching multi-argument method invocations.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import type { Method, MethodContext } from "./method.ts";

interface ResultsNode<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, ResultsNode<Return>>;
}

export function trieMemoize<This extends object, Args extends unknown[], Return>(
  method: (this: This, ...args: Args) => Return,
  _context?: ClassMethodDecoratorContext<This, (this: This, ...args: Args) => Return>
): (this: This, ...args: Args) => Return {
  const instanceRoots = new WeakMap<This, ResultsNode<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: ResultsNode<Return> | undefined = instanceRoots.get(this);
    if (!node) {
      node = { branches: new Map() };
      instanceRoots.set(this, node);
    }

    for (let i = 0; i < args.length; i++) {
      const arg = args[i];
      let branch: ResultsNode<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }

    if (!node.result) {
      node.result = { value: method.apply(this, args) };
    }

    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Stringified cache key on global Map.
// Leaks memory indefinitely, fails on cyclic structures, collisions on [object Object].
const globalCache = new Map<string, any>();
export function badMemoize(target: any, key: string, descriptor: PropertyDescriptor) {
  const orig = descriptor.value;
  descriptor.value = function(...args: any[]) {
    const cacheKey = JSON.stringify(args); // CRASH on circular references
    if (globalCache.has(cacheKey)) return globalCache.get(cacheKey); // Cross-instance collision
    const res = orig.apply(this, args);
    globalCache.set(cacheKey, res); // MEMORY LEAK: arguments never garbage collected
    return res;
  };
}
```

**VERIFICATION METHOD**:
```typescript
import { test, expect } from "bun:test";

test("trieMemoize isolates per-instance and handles complex references without serialization", () => {
  class Engine {
    public evalCount = 0;

    @trieMemoize
    public compute(obj: object, scalar: number): number {
      this.evalCount++;
      return scalar * 2;
    }
  }

  const e1 = new Engine();
  const e2 = new Engine();
  const ref = { id: "a" };

  expect(e1.compute(ref, 10)).toBe(20);
  expect(e1.compute(ref, 10)).toBe(20);
  expect(e1.evalCount).toBe(1);

  // Instance isolation test
  expect(e2.compute(ref, 10)).toBe(20);
  expect(e2.evalCount).toBe(1); // e2 has its own isolated cache root

  // Reference identity test
  expect(e1.compute({ id: "a" }, 10)).toBe(20);
  expect(e1.evalCount).toBe(2); // Different object reference, cache miss
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T11:14:37.867Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797765277867",
    "title": "Argument-Trie WeakMap Isolation for Zero-Leak Method Memoization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "3a11745b2bcb20cfbed2de7febc20782610790025c50f5733966ff7f29cdca5d"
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
        "Harvested/verified timestamp recorded: 2026-12-20T11:14:37.867Z"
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
  "auth_token": "ea37c348b5a5f00f6d86ce0968406371db4b40639dceb25a7fe237a9b56f8a78"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
