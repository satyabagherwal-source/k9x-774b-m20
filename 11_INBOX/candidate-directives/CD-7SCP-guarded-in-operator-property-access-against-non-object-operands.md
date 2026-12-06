# Candidate Directive: [CD-7SCP] Guarded In-Operator Property Access Against Non-Object Operands

<!-- PROVENANCE_START
{
  "source_repository": "nativewind-nativewind-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T22:36:18.763Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-nativewind-nativewind-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativewind-nativewind-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T22:36:18.763Z`  
> **Learning ID**: `LEARN-EVO-nativewind-nativewind-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T22:36:18.889Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796596578889",
    "title": "Guarded In-Operator Property Access Against Non-Object Operands",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nativewind-nativewind-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "978f95c1031b379b8d29ccf96ea3acd7501c6aa055c8f2452326f25f90684d72"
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
        "Harvested/verified timestamp recorded: 2026-12-06T22:36:18.889Z"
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
  "auth_token": "892bc59db375712fb7b563baf34dcf4f8e5993d4e9b1381674a9c934052ec241"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
