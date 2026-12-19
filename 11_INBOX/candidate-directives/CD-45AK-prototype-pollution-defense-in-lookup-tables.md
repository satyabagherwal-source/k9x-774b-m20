# Candidate Directive: [CD-45AK] Prototype Pollution Defense in Lookup Tables

<!-- PROVENANCE_START
{
  "source_repository": "clipy-recorder-clipy-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T11:29:21.182Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-clipy-recorder-clipy-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clipy-recorder-clipy-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T11:29:21.182Z`  
> **Learning ID**: `LEARN-EVO-clipy-recorder-clipy-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Lookup objects and record maps accessed with arbitrary external, user-supplied, or untrusted string keys MUST NOT be checked using the JavaScript `in` operator, property dereference (`obj[key]`), or default object literals. Lookup operations MUST either use `Object.hasOwn(obj, key)`, `Object.prototype.hasOwnProperty.call(obj, key)`, a `Map<string, T>`, or an object created via `Object.create(null)`.

**WHY**:
Standard JavaScript object literals inherit from `Object.prototype`. Checking membership via `key in obj` or evaluating `if (obj[key])` will yield true/defined for prototype property names (`"toString"`, `"valueOf"`, `"constructor"`, `"__proto__"`, `"hasOwnProperty"`). This causes systems to treat built-in prototype functions as valid configuration entries, leading to type crashes (e.g., `TypeError: obj[key].flatMap is not a function`) or security bypasses.

**WHEN TO APPLY**:
All JavaScript/TypeScript code mapping strings to models, handlers, enums, strategies, or CLI parameters.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified safe lookup using Object.hasOwn
export const LOCAL_MODELS = {
  "english-fast": { dir: "english-fast", channels: 1 },
  "multilingual": { dir: "multilingual", channels: 1 },
} as const;

export function modelStatus(name: string) {
  // Invariant: MUST use Object.hasOwn or Object.create(null)
  if (!Object.hasOwn(LOCAL_MODELS, name)) {
    throw new Error(`Unknown local model "${name}". Available models: ${Object.keys(LOCAL_MODELS).join(", ")}`);
  }
  return LOCAL_MODELS[name as keyof typeof LOCAL_MODELS];
}

// Alternative: Prototype-free dictionary
export const MODEL_REGISTRY = Object.assign(Object.create(null), {
  "english-fast": { dir: "english-fast" },
});
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: `in` or direct member lookup exposes Object.prototype properties
function unsafeModelCheck(name: string) {
  // "constructor" in LOCAL_MODELS evaluates to true!
  if (name in LOCAL_MODELS) {
    return LOCAL_MODELS[name].dir; // Crashes on "constructor": LOCAL_MODELS["constructor"].dir is undefined
  }
}
```

**VERIFICATION METHOD**:
Automated unit test asserting that standard prototype keys trigger expected rejection branches:
```typescript
import assert from "node:assert/strict";
for (const key of ["constructor", "toString", "__proto__", "hasOwnProperty"]) {
  assert.throws(() => modelStatus(key), /Unknown local model/);
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:29:21.356Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679761356",
    "title": "Prototype Pollution Defense in Lookup Tables",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "clipy-recorder-clipy-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a3703eee5148ebe5a8442e49e38310bf6acdfce8a2fc2a9a56b5818bfc1d0e3e"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:29:21.356Z"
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
  "auth_token": "0ba67538cbcdb0c984cc63eaf0bb4551259dc9e8f45165df0ec59184867a7a78"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
