# Candidate Directive: [CD-0JKE] Static Initialization Prototype Error Naming for V8 Stack Captures

<!-- PROVENANCE_START
{
  "source_repository": "NucleoidAI/Nucleoid",
  "source_url": "https://github.com/NucleoidAI/Nucleoid",
  "source_version": "f40e87d5",
  "license": "Apache-2.0",
  "timestamp": "2026-12-20T09:50:14.798Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nucleoidai-nucleoid",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NucleoidAI/Nucleoid](https://github.com/NucleoidAI/Nucleoid) (Revision: `f40e87d5`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-20T09:50:14.798Z`  
> **Learning ID**: `learn-github-nucleoidai-nucleoid`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Custom Error classes in TypeScript / JavaScript runtimes MUST assign their `name` property on the class prototype inside a static initialization block (`static { this.prototype.name = "..."; }`) rather than as an instance field property.

**WHY**:
The V8 JavaScript engine formats and captures the error stack trace (`Error.captureStackTrace` / `new Error(...)`) during the execution of the `super()` call inside the constructor. If `this.name = "CustomError"` is declared as an instance property, the field assignment occurs *after* `super()` returns. Consequently, the captured stack trace header retains the generic prefix `"Error"` instead of `"CustomError: <message>"`. Assigning the name on the prototype before instance construction guarantees that `super()` reads the correct constructor name immediately.

**WHEN TO APPLY**:
- All Node.js, V8, and browser TypeScript/JavaScript codebases defining custom error hierarchies.
- Diagnostics, telemetry, and forensic reporting systems relying on stack-trace inspection.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified from arc/src/core/errors.ts
export class NucleoidError extends Error {
  // Prototype property assignment happens during class evaluation
  static {
    this.prototype.name = "NucleoidError";
  }

  constructor(
    message: string,
    public readonly report: Record<string, unknown> = {},
    options?: ErrorOptions,
  ) {
    // V8 inspects `this.name` via prototype chain right here!
    super(message, options);
  }
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Instance field declaration initializes AFTER super() runs
export class BadError extends Error {
  // Field initializer runs AFTER super() completes
  override name = "BadError"; 

  constructor(message: string) {
    super(message); // Stack trace captured here still sees "Error" on the prototype
  }
}
```

**VERIFICATION METHOD**:
Instantiate the custom error: `const err = new NucleoidError("test")`. Assert that `err.stack?.startsWith("NucleoidError: test")` evaluates to `true` across V8/Node.js runtimes.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T09:50:14.797Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.66,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 66%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797760214797",
    "title": "Static Initialization Prototype Error Naming for V8 Stack Captures",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NucleoidAI/Nucleoid",
    "source_uri": "https://github.com/NucleoidAI/Nucleoid",
    "source_version": "HEAD",
    "content_hash": "06a1b10b618dfe20683743f12e02d26a4c0f25451f1f20ea7de30a113a782844"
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
        "Harvested/verified timestamp recorded: 2026-12-20T09:50:14.797Z"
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
  "auth_token": "ad55394febdcb18dd47c7948ce0ca8643aa7d71bc1739eb85b3e313a7080bd32"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
