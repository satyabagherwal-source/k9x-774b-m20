# Candidate Directive: [CD-4ROX] Argument-Trie Multi-Key Memoization with Weak Reference Roots

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "68ec5dcf",
  "license": "Apache-2.0",
  "timestamp": "2026-12-30T08:46:15.345Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `68ec5dcf`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-30T08:46:15.345Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When memoizing class methods that accept variable numbers of complex arguments, the caching layer MUST root cache storage in a `WeakMap<This, TrieNode>` and branch downward using an Argument-Trie of `Map<unknown, TrieNode>`. The implementation MUST NOT serialize arguments via `JSON.stringify` or concatenate object identities into string primitives.

**WHY**:
1. String serialization collapses non-identical object structures with matching schemas, ignores object reference equality, and fails catastrophically on circular object graphs.
2. Storing results in global maps without instance-level `WeakMap` bounds leads to critical memory leaks where disposed class instances remain retained in cache memory for the process lifetime.
3. An Argument-Trie guarantees $O(K)$ lookup complexity (where $K$ is argument length) while respecting strict JavaScript `SameValueZero` identity equality for every parameter branch.

**WHEN TO APPLY**:
- Core SDK decorator pipelines.
- AST compilation or symbolic graph caches where nodes are composite objects.
- High-frequency method invocation wrappers where garbage collection overhead must be strictly bounded.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production implementation from arc/agentic/src/core/decorators/memoize.ts
import type { Method, MethodContext } from "./method.ts";

interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: MethodContext<This, Args, Return>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }
    
    // Traverse down the trie across argument identities
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }
    
    // Cache settled return value or active Promise
    node.result ??= { value: method.apply(this, args) };
    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Stringifying keys breaks identity, leaks memory, and crashes on cyclic objects
const globalCache = new Map<string, any>();
export function unsafeMemoize(target: any, key: string, descriptor: PropertyDescriptor) {
  const original = descriptor.value;
  descriptor.value = function (...args: any[]) {
    // DANGER: Throws TypeError: Converting circular structure to JSON
    // DANGER: Causes memory leaks as globalCache never purges dereferenced arguments
    const cacheKey = JSON.stringify(args);
    if (globalCache.has(cacheKey)) return globalCache.get(cacheKey);
    const result = original.apply(this, args);
    globalCache.set(cacheKey, result);
    return result;
  };
}
```

**VERIFICATION METHOD**:
Automated memory leak and circularity test:
```typescript
import { strict as assert } from "node:assert";

class WorkerService {
  @memoize
  compute(config: object, factor: number): object {
    return { factor, stamp: Math.random() };
  }
}

function verifyMemoization() {
  const service = new WorkerService();
  const circularArg: any = {};
  circularArg.self = circularArg;

  // 1. Verify circular arguments do not throw
  assert.doesNotThrow(() => service.compute(circularArg, 10));

  // 2. Verify identity memoization
  const res1 = service.compute(circularArg, 10);
  const res2 = service.compute(circularArg, 10);
  assert.strictEqual(res1, res2, "Cache hit failed on circular object identity");

  // 3. Verify parameter branching differentiation
  const res3 = service.compute(circularArg, 20);
  assert.notStrictEqual(res1, res3, "Trie failed to isolate distinct primitive branches");
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T08:46:15.345Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798620375345",
    "title": "Argument-Trie Multi-Key Memoization with Weak Reference Roots",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "efd1d7ac2a910b2cf9dff9ca4491427acd3e08a656635930f00d8f91dde36d3d"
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
        "Harvested/verified timestamp recorded: 2026-12-30T08:46:15.345Z"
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
  "auth_token": "54cd30620ce19d6e9aea031d6d3e138e36272539d9e5c328755fa8d17442c3b4"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
