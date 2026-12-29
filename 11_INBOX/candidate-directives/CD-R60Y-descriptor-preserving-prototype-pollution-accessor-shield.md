# Candidate Directive: [CD-R60Y] Descriptor-Preserving Prototype Pollution & Accessor Shield

<!-- PROVENANCE_START
{
  "source_repository": "axios/axios",
  "source_url": "https://github.com/axios/axios",
  "source_version": "e9c14fc8",
  "license": "MIT",
  "timestamp": "2026-12-29T12:31:57.250Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-axios-axios",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [axios/axios](https://github.com/axios/axios) (Revision: `e9c14fc8`).  
> **License**: MIT | **Timestamp**: `2026-12-29T12:31:57.250Z`  
> **Learning ID**: `learn-github-axios-axios`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When deep-merging, cloning, or serializing arbitrary objects provided by the caller or external runtime environments, the parser **MUST NOT** evaluate object properties using direct property accessors (`obj[key]`) on unknown objects, and **MUST NOT** copy properties using unvetted shallow assignments (`Object.assign` or `...spread`). It **MUST** inspect property descriptors via `Object.getOwnPropertyDescriptor()` to verify that a property is an own, enumerable data property before reading or transferring it, and explicitly skip `__proto__`, `constructor`, and `prototype`.

**WHY**:
Direct access (`source[key]`) executes arbitrary getter functions configured on caller objects or injected via prototype pollution. If a getter throws, accesses network/file IO, or triggers side effects (such as recursive state updates), the merge/serialization pipeline crashes or becomes non-deterministic. Furthermore, assigning `__proto__` via ordinary property access sets the prototype of the target rather than defining an own property, potentially overriding the target's methods and opening critical object-injection vectors.

**WHEN TO APPLY**:
Apply in configuration mergers, deep cloning utilities, serialization frameworks, and error snapshot loggers processing untrusted inputs or complex objects spanning foreign execution realms.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified pattern derived from lib/core/mergeConfig.js and lib/core/AxiosError.js
function readSafeDataProperty(source, key, allowInherited = false) {
  let target = source;
  const seen = new Set();

  while (target && !seen.has(target)) {
    seen.add(target);
    const descriptor = Object.getOwnPropertyDescriptor(target, key);

    if (descriptor) {
      // Must be a data descriptor; accessors (get/set) evaluate unsafe code
      return 'value' in descriptor ? descriptor.value : undefined;
    }

    if (!allowInherited) {
      return undefined;
    }

    target = Object.getPrototypeOf(target);
  }

  return undefined;
}

function safeCloneConfig(source) {
  // Use a null-prototype dictionary to eliminate Object.prototype contamination
  const result = Object.create(null);

  // Restore necessary non-enumerable utilities without inheriting prototype properties
  Object.defineProperty(result, 'hasOwnProperty', {
    __proto__: null,
    value: Object.prototype.hasOwnProperty,
    enumerable: false,
    writable: true,
    configurable: true
  });

  const keys = Object.keys(source);
  for (let i = 0; i < keys.length; i++) {
    const key = keys[i];
    // Reject dangerous prototype poisoning keys
    if (key === '__proto__' || key === 'constructor' || key === 'prototype') {
      continue;
    }

    const descriptor = Object.getOwnPropertyDescriptor(source, key);
    if (descriptor && descriptor.enumerable) {
      result[key] = 'value' in descriptor ? descriptor.value : undefined;
    }
  }

  return result;
}
```

**NEGATIVE CONSTRAINT**:
```javascript
// ANTI-PATTERN: Direct iteration and spread trigger getters and prototype pollution
function unsafeMerge(target, source) {
  for (const key in source) {
    // 1. Invokes getter on source[key] immediately
    // 2. If key === '__proto__', alters target's prototype rather than copying a key!
    target[key] = source[key];
  }
  return target;
}
```

**VERIFICATION METHOD**:
Run property injection regression tests:
1. Provide `{ __proto__: { polluted: true } }` to the merger and verify `({}).polluted === undefined`.
2. Provide an object containing a throwing getter (`Object.defineProperty({}, 'boom', { get() { throw new Error(); }, enumerable: true })`) and confirm that `readSafeDataProperty` returns `undefined` without executing the getter or throwing.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T12:31:57.250Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798547517250",
    "title": "Descriptor-Preserving Prototype Pollution & Accessor Shield",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "axios/axios",
    "source_uri": "https://github.com/axios/axios",
    "source_version": "HEAD",
    "content_hash": "741338a76b29a33ace98ed460c90c1530a2bd0dbd69d8493ee248ad3086c6ca2"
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
        "Harvested/verified timestamp recorded: 2026-12-29T12:31:57.250Z"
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
  "auth_token": "731da9b536d68d9ac128b215562f57299d3e3a7d6d562027188bf73510621f82"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
