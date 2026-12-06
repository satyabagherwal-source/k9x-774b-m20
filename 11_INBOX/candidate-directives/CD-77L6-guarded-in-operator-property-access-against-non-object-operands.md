# Candidate Directive: [CD-77L6] Guarded In-Operator Property Access Against Non-Object Operands

<!-- PROVENANCE_START
{
  "source_repository": "nativewind/nativewind",
  "source_url": "https://github.com/nativewind/nativewind",
  "source_version": "e2446dc5",
  "license": "MIT",
  "timestamp": "2026-12-06T22:35:51.978Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nativewind-nativewind",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativewind/nativewind](https://github.com/nativewind/nativewind) (Revision: `e2446dc5`).  
> **License**: MIT | **Timestamp**: `2026-12-06T22:35:51.978Z`  
> **Learning ID**: `learn-github-nativewind-nativewind`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before evaluating property membership using the `in` operator (`key in target`), you MUST assert that `target !== null && (typeof target === "object" || typeof target === "function")`. You MUST NOT evaluate `key in target` directly on untyped style records, component props, or dynamic polymorphic arguments.

**WHY**:
In JavaScript, executing `'style' in value` when `value` evaluates to a primitive (string, number, boolean, symbol, undefined, or null) throws a fatal runtime exception: `TypeError: right operand of 'in' is not an object`. In React Native component libraries, props such as `indicatorStyle="white"` or `tintColor="blue"` pass string primitives into style extractors expecting complex style dictionaries.

**WHEN TO APPLY**:
Apply inside all style processors, Babel visitor AST analyzers, property normalization layers, and React Native component prop mappers.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Complete, working, production-grade pattern
export function hasProperty<K extends PropertyKey>(
  target: unknown,
  prop: K,
): target is Record<K, unknown> {
  return (
    typeof target === "object" &&
    target !== null &&
    !Array.isArray(target) &&
    Reflect.has(target, prop)
  );
}

export function extractComponentStyle(propValue: unknown): Record<string, unknown> | null {
  if (!hasProperty(propValue, "style")) {
    return null;
  }
  const candidate = propValue.style;
  return typeof candidate === "object" && candidate !== null
    ? (candidate as Record<string, unknown>)
    : null;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Concrete anti-pattern to NEVER write
export function unsafeExtractStyle(propValue: any) {
  // FATAL: If propValue is "white" (indicatorStyle={'white'}), this crashes the app!
  if ("style" in propValue) {
    return propValue.style;
  }
  return null;
}
```

**VERIFICATION METHOD**:
Enforce TypeScript ESLint rule `@typescript-eslint/no-unsafe-member-access` alongside unit tests exercising all primitive types against property inspection utilities:
```typescript
describe("hasProperty safety guard", () => {
  test.each([null, undefined, "white", 100, true, Symbol("test")])(
    "safely handles non-object primitive %p without throwing",
    (primitive) => {
      expect(() => hasProperty(primitive, "indicatorStyle")).not.toThrow();
      expect(hasProperty(primitive, "indicatorStyle")).toBe(false);
    },
  );
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T22:35:51.978Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796596551978",
    "title": "Guarded In-Operator Property Access Against Non-Object Operands",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nativewind/nativewind",
    "source_uri": "https://github.com/nativewind/nativewind",
    "source_version": "HEAD",
    "content_hash": "57d189d1a0b7c724d536d21790ac5af0abb7e13327d4759d32c88e653916c71f"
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
      "score": 1,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
        "Expresses generalized engineering invariants (2 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T22:35:51.978Z"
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
  "auth_token": "e3ba27913b4b55cf3803ae65255b66e2b115336019b9d98b19fb2be06bbd57b3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
