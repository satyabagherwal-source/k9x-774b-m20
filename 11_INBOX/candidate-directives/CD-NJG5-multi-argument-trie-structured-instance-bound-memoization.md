# Candidate Directive: [CD-NJG5] Multi-Argument Trie-Structured Instance-Bound Memoization

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "a430ab4e",
  "license": "Apache-2.0",
  "timestamp": "2026-12-25T09:06:29.813Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `a430ab4e`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-25T09:06:29.813Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Memoization of multi-argument functions MUST partition cache ownership by receiver identity (`this`) via a root `WeakMap`, followed by a recursive prefix Trie constructed from value identity `Map<unknown, Results<Return>>`. Cached results MUST distinguish between uncomputed state (`undefined`) and cached falsy or `undefined` returns via an explicit wrapper object (`{ readonly value: Return }`).

**WHY**:
Flat-key stringification memoization (e.g., `JSON.stringify(args)`) causes critical security and correctness defects:
- Circular references crash the JSON serializer.
- Object identity is lost: `{ id: 1 }` and `{ id: 1 }` are treated as equal, bypassing referential equality constraints.
- Symbol or function arguments are silently dropped or stringified to `null`.
- Memory leaks: caching on a global map prevents instances and arguments from being garbage-collected.
- Falsy collision: storing raw results directly as `node.result ??= method()` causes functions returning `undefined`, `null`, `false`, or `0` to re-execute every time because the nullish check evaluates to true.

**WHEN TO APPLY**:
High-frequency declarative evaluation engines, AST compilation caching, dependency graph resolution steps, and immutable logic query evaluators.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
type Method<This, Args extends unknown[], Return> = (
  this: This,
  ...args: Args
) => Return;

interface Results<Return> {
  result?: { readonly value: Return };
  readonly branches: Map<unknown, Results<Return>>;
}

export function memoize<This extends object, Args extends unknown[], Return>(
  method: Method<This, Args, Return>,
  _context: ClassMethodDecoratorContext<This, Method<This, Args, Return>>,
): Method<This, Args, Return> {
  const results = new WeakMap<This, Results<Return>>();

  return function (this: This, ...args: Args): Return {
    let node: Results<Return> | undefined = results.get(this);
    if (!node) {
      node = { branches: new Map() };
      results.set(this, node);
    }

    // Traverse the argument trie by value identity
    for (const arg of args) {
      let branch: Results<Return> | undefined = node.branches.get(arg);
      if (!branch) {
        branch = { branches: new Map() };
        node.branches.set(arg, branch);
      }
      node = branch;
    }

    // Explicit wrapper prevents re-evaluating methods returning undefined or false
    if (!node.result) {
      node.result = { value: method.apply(this, args) };
    }
    return node.result.value;
  };
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Primitive serialization and unboxed nullish assignment
const cache = new Map<string, any>();
function badMemoize(...args: any[]) {
  const key = args.join(":"); // Collides: ([1, "2"]) vs (["1", 2]), breaks on objects
  let res = cache.get(key);
  if (!res) { // Fails on 0, false, "", and re-evaluates repeatedly!
    res = compute(...args);
    cache.set(key, res);
  }
  return res;
}
```

**VERIFICATION METHOD**:
Run unit assertions where the target method returns `undefined`, `false`, and `0`. Verify via a call-counter spy that the method is executed exactly once across repeated calls. Verify that calling with two structurally identical but referentially distinct object references `{}` triggers separate cache branches.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:06:29.812Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189589812",
    "title": "Multi-Argument Trie-Structured Instance-Bound Memoization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "8134b919e84d434e47673999d4a7726b2ce914fee11448903d9d0d043664aa83"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:06:29.812Z"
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
  "auth_token": "2398a05cc204697caf69788e5183e8430f383884216ab911c8a184f1ace92f25"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
