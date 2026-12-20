# Candidate Directive: [CD-C8Y4] Protobuf Wire Reflection Canonicalization

<!-- PROVENANCE_START
{
  "source_repository": "berty-berty-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-20T08:07:22.243Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-berty-berty-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty-berty-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-20T08:07:22.243Z`  
> **Learning ID**: `LEARN-EVO-berty-berty-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When dispatching dynamic RPC calls across a language serialization bridge (such as Protobuf-over-gRPC between TypeScript and Go/Rust/C++), the client-side dispatcher **MUST** sanitize package-qualified type names by systematically stripping leading hierarchical namespace qualifiers (`.`) and validating parent existence before resolving RPC handlers.

**WHY**:
The Protobuf internal descriptor tree retains root indicators (e.g. `.berty.messenger.v1.MessengerService`) to delineate global namespace lookups from local lexical scopes. Passing unstripped names causes foreign runtime reflection routers (e.g., gRPC Go handler dispatchers or dynamic method tables) to fail with unhandled `MethodNotFound` or produce malformed multiplexing keys in multiplexed byte streams.

**WHEN TO APPLY**:
Dynamic gRPC-Web clients, custom Protobuf RPC bridges, and TypeScript/Go interop layers dynamically resolving methods via `protobuf.js` or `@bufbuild/protobuf`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import * as pb from 'protobufjs'

/**
 * Normalizes full Protobuf service names across JNI/Cgo serialization boundaries.
 * Invariant: Always returns uniform package notation (e.g., "berty.messenger.v1.Service").
 */
export const extractCanonicalServiceName = <T extends pb.Method>(method: T): string => {
    if (!method || !method.parent) {
        throw new TypeError('Invariant violation: Protobuf method lacks valid parent service descriptor');
    }
    const rawFullName = method.parent.fullName;
    if (typeof rawFullName !== 'string' || rawFullName.length === 0) {
        throw new Error('Invariant violation: Service parent has invalid fullName descriptor');
    }
    // Strip leading dot if present, guaranteeing idempotent serialization
    return rawFullName.charCodeAt(0) === 46 /* '.' */ ? rawFullName.slice(1) : rawFullName;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct, unchecked method path resolution
export const getServiceNameUnsafe = (method: any) => {
    // VIOLATION: Passes leading '.' directly down to the bridge,
    // resulting in routing failure on strict gRPC service registries
    return method.parent.fullName;
}
```

**VERIFICATION METHOD**:
Execute unit tests validating canonical string output across nested and top-level packages:
```typescript
import { describe, it, expect } from 'vitest'
import * as pb from 'protobufjs'
import { extractCanonicalServiceName } from './utils'

describe('extractCanonicalServiceName', () => {
    it('strips leading root symbol correctly', () => {

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:22.443Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754042443",
    "title": "Protobuf Wire Reflection Canonicalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty-berty-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "65800fec0c8fa801a9d91470af62ad4661595db284038dd6246cbdd01761c7e4"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:22.443Z"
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
  "auth_token": "67ff0e56ab5e2049a39aa3ef22e7764c9f4cbc75ca77057c32a6ea1757fac0df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
