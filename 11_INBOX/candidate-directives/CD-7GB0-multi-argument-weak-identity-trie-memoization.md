# Candidate Directive: [CD-7GB0] Multi-Argument Weak-Identity Trie Memoization

<!-- PROVENANCE_START
{
  "source_repository": "nucleoidai-nucleoid-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:57:19.504Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nucleoidai-nucleoid-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nucleoidai-nucleoid-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:57:19.504Z`  
> **Learning ID**: `LEARN-EVO-nucleoidai-nucleoid-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:57:19.691Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798361839691",
    "title": "Multi-Argument Weak-Identity Trie Memoization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nucleoidai-nucleoid-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "22a783961e4b1bf64db134a8e7822b04d4b607ec2ec512700a5c2e3e62e76a58"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-27T08:57:19.691Z"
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
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [],
  "auth_token": "71a115cd91e5d122b7f97f4466b08636a0f5bc32a8901ffbd211fe22283d4010"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
