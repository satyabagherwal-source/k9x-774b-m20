# Candidate Directive: [CD-C2TL] Protobuf Wire Reflection Canonicalization

<!-- PROVENANCE_START
{
  "source_repository": "berty/berty",
  "source_url": "https://github.com/berty/berty",
  "source_version": "86cccc9d",
  "license": "NOASSERTION",
  "timestamp": "2026-12-20T08:07:14.505Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-berty-berty",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [berty/berty](https://github.com/berty/berty) (Revision: `86cccc9d`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-20T08:07:14.505Z`  
> **Learning ID**: `learn-github-berty-berty`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
        const mockMethod = { parent: { fullName: '.tech.berty.Service' } } as unknown as pb.Method;
        expect(extractCanonicalServiceName(mockMethod)).toBe('tech.berty.Service');
    });

    it('preserves already canonical service names', () => {
        const mockMethod = { parent: { fullName: 'tech.berty.Service' } } as unknown as pb.Method;
        expect(extractCanonicalServiceName(mockMethod)).toBe('tech.berty.Service');
    });

    it('throws on null or undefined parent', () => {
        const mockMethod = { parent: null } as unknown as pb.Method;
        expect(() => extractCanonicalServiceName(mockMethod)).toThrow();
    });
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-20T08:07:14.504Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797754034504",
    "title": "Protobuf Wire Reflection Canonicalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "berty/berty",
    "source_uri": "https://github.com/berty/berty",
    "source_version": "HEAD",
    "content_hash": "7874c3561d09437a82fe0cb0b7406b301dd4b23e4279ca2e93b8ba2cb74c51f6"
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
        "Harvested/verified timestamp recorded: 2026-12-20T08:07:14.504Z"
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
  "auth_token": "bae6a8e108f340d41e3310b63d22a6b687b6570b492f7bf12daa6cac2ccc0a11"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
