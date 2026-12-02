# Candidate Directive: [CD-BAI5] AOT and bun check: fix module loading, test runs and errors that depend on threa

<!-- PROVENANCE_START
{
  "source_repository": "oven-sh/bun",
  "source_url": "https://github.com/oven-sh/bun",
  "source_version": "4fef7d96",
  "license": "NOASSERTION",
  "timestamp": "2026-12-02T09:28:32.237Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-oven-sh-bun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [oven-sh/bun](https://github.com/oven-sh/bun) (Revision: `4fef7d96`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-02T09:28:32.237Z`  
> **Learning ID**: `learn-github-oven-sh-bun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `docs/compiler/compatibility.mdx`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in oven-sh/bun. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `eb0ed8ad`: AOT and bun check: fix module loading, test runs and errors that depend on threads. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `docs/compiler/compatibility.mdx`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
- Replacing, redefining or deleting one of these globals: `Object`, `Array`, `String`, `Number`, `Boolean`, `BigInt`, `Symbol`, `RegExp`, `Map`, `Set`, `WeakSet`, `Math`, `JSON`, `Reflect`, `Proxy`, `Atomics`, `ArrayBuffer`, the typed arrays, `globalThis` and `process`. So `Array = List`, `globalThis.Array = List`, `Object.defineProperty(globalThis, "Math", d)` and `delete globalThis.JSON` throw.
- What the language looks up by itself, added to a prototype that doesn't have it: `Array.prototype[Symbol.toPrimitive]`, `Array.prototype.then`, `Array.prototype.toJSON`, `RegExp.prototype.toJSON`, `Array.prototype[0]`, `Function.prototype.prototype`.
- Code from a string can `import()` your entry points. Any other file may throw `Cannot load`, and a `require()` written in such code may throw `MODULE_NOT_FOUND`. Pass the module to that code instead. From a JSON file in the executable it gets the `default` export. A named one throws a `ReferenceError` when it's read, unless an `import` of yours names it. `new Function("path", "return import(path)")` and `eval("import('./a.js')")`, with strings that are written out like that, are compiled as that `import()`. If your program has replaced `ev
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
- Replacing a global that the language itself uses: `globalThis.Array = List`, `globalThis.Map = Other`.
- What the language looks up by itself, added to a prototype that doesn't have it: `Array.prototype[Symbol.toPrimitive]`, `Array.prototype.then`, `Array.prototype.toJSON`, `RegExp.prototype.toJSON`, `Array.prototype[0]`.
- Code from a string can `import()` your entry points. Any other file may throw `Cannot load`. Pass the module to that code instead. From a JSON file in the executable it gets the `default` export. A named one throws a `ReferenceError` when it's read, unless an `import` of yours names it. `new Function("path", "return import(path)")` and `eval("import('./a.js')")`, with strings that are written out like that, are compiled as that `import()`. If your program has replaced `eval` or `Function` when such a call runs, the replacement is called where the build can see that you replace it (`globalThis.eval = f`, `Object.assign(globalThis, { eval: f })`, `Object.defineProperty(globalThis, "eval", { value: f })`). Otherwise the call throws an `EvalError`.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `eb0ed8ad` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T09:28:32.235Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796203712235",
    "title": "AOT and bun check: fix module loading, test runs and errors that depend on threa",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "oven-sh/bun",
    "source_uri": "https://github.com/oven-sh/bun",
    "source_version": "HEAD",
    "content_hash": "ec3c25f0963324d39b53cdc58418469e790c18fab1f3760effb7ce1901a3b63b"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Harvested/verified timestamp recorded: 2026-12-02T09:28:32.235Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "12a3e0194a0a98e105ba00b9300e25b11b342f769baca068efe4ebea03e502e5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
