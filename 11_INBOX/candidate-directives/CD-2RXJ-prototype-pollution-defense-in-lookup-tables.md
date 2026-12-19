# Candidate Directive: [CD-2RXJ] Prototype Pollution Defense in Lookup Tables

<!-- PROVENANCE_START
{
  "source_repository": "clipy-recorder/clipy",
  "source_url": "https://github.com/clipy-recorder/clipy",
  "source_version": "db7cee28",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T11:28:17.383Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-clipy-recorder-clipy",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [clipy-recorder/clipy](https://github.com/clipy-recorder/clipy) (Revision: `db7cee28`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T11:28:17.383Z`  
> **Learning ID**: `learn-github-clipy-recorder-clipy`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:28:17.382Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679697382",
    "title": "Prototype Pollution Defense in Lookup Tables",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "clipy-recorder/clipy",
    "source_uri": "https://github.com/clipy-recorder/clipy",
    "source_version": "HEAD",
    "content_hash": "4edb0e564bba44314442c0a4639000dec7f1d4e0bc35b904c3229fc6aee3c5c6"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:28:17.382Z"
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
  "auth_token": "e20847e21bc30c9aed8f9d9492a57456babf661bbb43f4374d828bfd603b5b2a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
