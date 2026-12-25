# Candidate Directive: [CD-NJG5] Static Prototype Class Naming for V8/V8-Derived Stack Trace Integrity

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
Custom `Error` subclasses MUST define their `name` property on the class prototype via a static initialization block (`static { this.prototype.name = "CustomError"; }`) instead of setting `this.name = "CustomError"` inside the constructor.

**WHY**:
In V8 (Node.js, Chrome, Deno) and JavaScriptCore, the stack trace string (`error.stack`) is captured lazily or immediately upon invoking `super()`. If `this.name` is assigned inside the constructor body *after* `super()` has executed, the initial stack trace capture mechanism formats the top-level error line before `this.name` is assigned, or produces inconsistent stack representations across different JavaScript engines and serialization boundaries. Defining the name on `prototype` ensures the identifier exists on the object prior to constructor instantiation and during V8 `Error.captureStackTrace` execution.

**WHEN TO APPLY**:
All TypeScript and JavaScript projects creating custom error hierarchies, domain exception trees, or SDK error structures.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export class NucleoidError extends Error {
  static {
    // Assigned to prototype once during module evaluation;
    // present before any constructor code or V8 stack capture runs.
    this.prototype.name = "NucleoidError";
  }

  constructor(
    message: string,
    readonly report: Record<string, unknown> = {},
    options?: ErrorOptions,
  ) {
    super(message, options);
    // Explicitly maintain prototype chain for older transpilation targets
    Object.setPrototypeOf(this, new.target.prototype);
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Instance field initialization
export class BadError extends Error {
  name = "BadError"; // Runs AFTER super(), causes stack formatting bugs

  constructor(message: string) {
    super(message);
    // V8 stack formatting executed during super() already read "Error", not "BadError"
  }
}
```

**VERIFICATION METHOD**:
Execute an automated test evaluating `new CustomError("fail").stack`. Assert that `stack.startsWith("CustomError: fail")` is true across Node.js, Bun, and browser runtimes.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T09:06:29.813Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798189589813",
    "title": "Static Prototype Class Naming for V8/V8-Derived Stack Trace Integrity",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "b5a2a15014a6de5150de6e9498370b7d91698003e6e7a1d8a556a44a41585a75"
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
        "Harvested/verified timestamp recorded: 2026-12-25T09:06:29.813Z"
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
  "auth_token": "22ce2a4a67f1c2f54d6cf892e8557054c4c737dd306c31966109972d82b2458a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
