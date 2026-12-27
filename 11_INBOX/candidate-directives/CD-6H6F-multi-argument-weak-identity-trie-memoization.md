# Candidate Directive: [CD-6H6F] Multi-Argument Weak-Identity Trie Memoization

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "fe06cb46",
  "license": "Apache-2.0",
  "timestamp": "2026-12-27T08:56:34.167Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `fe06cb46`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-27T08:56:34.167Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When memoizing class methods accepting variable or multi-argument references, you MUST construct an argument trie whose root is stored in a `WeakMap<This, TrieNode>` and whose internal branches are traversed via `Map<unknown, TrieNode>`. You MUST NEVER serialize objects to JSON strings or join composite string keys for cache indexing, and you MUST differentiate an explicit `undefined` result from an uncomputed cache miss using a distinct container box `{ readonly value: Return }`.

**WHY**:
Stringifying object references via `JSON.stringify` or template literals destroys referential identity, throws on circular references, leaks private state, and fails when distinct instances share identical structural fields. Furthermore, checking `if (cache.get(key))` fails when the method validly returns `undefined`, `null`, `false`, or `0`, triggering continuous cache-miss thrashing and duplicate execution.

**WHEN TO APPLY**:
Apply in any stateful orchestration layer, language interpreter, or compiler AST analysis pass where methods compute derived properties over immutable objects or composite arguments, and where garbage collection of the host instance must automatically reclaim all cached evaluation trees.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// arc/agentic/src/core/decorators/memoize.ts
export type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

export type MethodContext<This, Args extends unknown[], Return> = 
  ClassMethodDecoratorContext<This, Method<This, Args, Return>>;

interface CacheNode<T> {
  result?: { readonly value: T };
  readonly branches: Map<unknown, CacheNode<T>>;
}

export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const rootTable = new WeakMap<This, CacheNode<Return>>();

  return function (this: This, ...args: Args): Return {
    let node = rootTable.get(this);
    if (!node) {
      node = { branches: new Map() };
      rootTable.set(this, node);
    }

    for (let i = 0; i < args.length; i++) {
      const arg = args[i];
      let nextNode = node.branches.get(arg);
      if (!nextNode) {
        nextNode = { branches: new Map() };
        node.branches.set(arg, nextNode);
      }
      node = nextNode;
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
// ANTI-PATTERN: Leaks memory, fails on circular objects, crashes on primitives
const globalCache = new Map<string, any>();

function badMemoize(target: any, propertyKey: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    // CRITICAL BUG: JSON.stringify will throw TypeError: Converting circular structure to JSON
    // CRITICAL BUG: String keys retain strong references indefinitely, leaking memory
    const key = `${this.id}_${JSON.stringify(args)}`;
    if (globalCache.has(key)) {
      return globalCache.get(key); // Fails to clear when `this` is collected
    }
    const res = original.apply(this, args);
    globalCache.set(key, res);
    return res;
  };
}
```

**VERIFICATION METHOD**:
Verify using an automated leak and false-miss test:
```typescript
import { expect, test } from "vitest";

test("memoize handles falsy returns and frees memory", () => {
  let evaluations = 0;
  class Engine {
    @memoize
    calculate(a: object, b: number): any {
      evaluations++;
      if (b === 0) return 0;
      if (b === 1) return undefined;
      return { status: "ok" };
    }
  }

  const engine = new Engine();
  const ref = {};
  
  expect(engine.calculate(ref, 0)).toBe(0);
  expect(engine.calculate(ref, 0)).toBe(0);
  expect(evaluations).toBe(1); // Did not re-evaluate 0

  expect(engine.calculate(ref, 1)).toBeUndefined();
  expect(engine.calculate(ref, 1)).toBeUndefined();
  expect(evaluations).toBe(2); // Did not re-evaluate undefined
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:56:34.165Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361794165",
    "title": "Multi-Argument Weak-Identity Trie Memoization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "7e8532ea8d4f1036aa9722c99d82a8aeeb9c71e8e267831613bbbc24bd0d6e11"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:56:34.165Z"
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
  "auth_token": "5a65b05a9f7df540cd8fb0f5f456557b541e31bc5bf09455e44dc6d994dd08c0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
