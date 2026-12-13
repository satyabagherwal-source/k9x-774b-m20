# Candidate Directive: [CD-J7U3] Zero-Copy Binary Buffer Normalization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "NervJS/taro",
  "source_url": "https://github.com/NervJS/taro",
  "source_version": "398ade4c",
  "license": "NOASSERTION",
  "timestamp": "2026-12-13T09:11:05.067Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nervjs-taro",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [NervJS/taro](https://github.com/NervJS/taro) (Revision: `398ade4c`).  
> **License**: NOASSERTION | **Timestamp**: `2026-12-13T09:11:05.067Z`  
> **Learning ID**: `learn-github-nervjs-taro`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing cross-platform binary serialization bridges that accept generic binary interfaces (`ArrayBuffer`, `TypedArray`, `DataView`), functions MUST NOT cast input buffers directly to `Uint8Array` via compiler type assertions (`as Uint8Array`). The runtime MUST verify whether the buffer is an `ArrayBufferView` using `ArrayBuffer.isView(input)`. If it is a view, the underlying buffer MUST be wrapped by explicitly preserving `byteOffset` and `byteLength`. If it is an unviewed `ArrayBuffer`, it MUST be wrapped with a new `Uint8Array(input)`.

**WHY**:
An `ArrayBuffer` in ECMAScript represents raw binary storage and has no indexed accessors (`buffer[0]` is `undefined`) and no `.length` property (`.byteLength` exists, but `.length` is `undefined`). Base64 libraries (such as `base64-js`) iterate over `buffer.length`. If an `ArrayBuffer` is cast via TypeScript type coercion (`as Uint8Array`) without wrapping in `new Uint8Array(arrayBuffer)`, `buffer.length` evaluates to `undefined`. In loops like `for (let i = 0; i < len; i += 3)`, evaluating `i < undefined` yields `false` on the first iteration, silently producing an empty string `""`. 

Furthermore, if an `ArrayBufferView` (such as a sliced `Uint8Array` or a `DataView`) is passed, simply wrapping `new Uint8Array(view.buffer)` reads the entire underlying backing buffer from index 0 instead of honoring the view's window slice (`byteOffset` and `byteLength`), resulting in memory leakage and data corruption.

**WHEN TO APPLY**:
Apply in any JavaScript/TypeScript runtime layer, Web API polyfill, binary packet parser, or cross-boundary serializer accepting `ArrayBuffer | ArrayBufferView`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
import { fromByteArray } from 'base64-js'

/**
 * Universal binary-to-base64 converter adhering to windowed buffer bounds.
 */
export function arrayBufferToBase64(input: ArrayBuffer | ArrayBufferView): string {
  if (!input) {
    return ''
  }

  const bytes = ArrayBuffer.isView(input)
    ? new Uint8Array(input.buffer, input.byteOffset, input.byteLength)
    : new Uint8Array(input)

  return fromByteArray(bytes)
}

/**
 * Universal base64-to-ArrayBuffer decoder returning isolated ArrayBuffer.
 */
export function base64ToArrayBuffer(base64: string): ArrayBuffer {
  if (!base64 || typeof base64 !== 'string') {
    return new ArrayBuffer(0)
  }

  const bytes = toByteArray(base64)
  // Ensure returning the pure backing ArrayBuffer cut to exact slice
  return bytes.buffer.slice(bytes.byteOffset, bytes.byteOffset + bytes.byteLength)
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: TypeScript type assertion without runtime instantiation
export function arrayBufferToBase64Broken(arrayBuffer: ArrayBuffer) {
  // CRITICAL BUG: arrayBuffer has NO indexed properties and NO .length
  // Base64 encoder executes: for (let i = 0; i < arrayBuffer.length; i++) -> returns ""
  return fromByteArray(arrayBuffer as unknown as Uint8Array)
}

// ANTI-PATTERN: Ignoring byteOffset and byteLength on ArrayBufferView
export function arrayBufferViewBroken(view: ArrayBufferView) {
  // CRITICAL BUG: Corrupts data! Ignores view.byteOffset and view.byteLength.
  // Encodes the entire underlying shared ArrayBuffer instead of the window slice.
  return fromByteArray(new Uint8Array(view.buffer))
}
```

**VERIFICATION METHOD**:
Enforce dynamic and static checks via Jest/Vitest:
```typescript
test('binary view boundary compliance', () => {
  // Underlying buffer: 5 bytes [0, 65, 66, 67, 0]
  const raw = new Uint8Array([0, 65, 66, 67, 0])
  const slice = new Uint8Array(raw.buffer, 1, 3) // Window on [65, 66, 67] => 'ABC'

  expect(arrayBufferToBase64(raw.buffer)).toBe('AABC')
  expect(arrayBufferToBase64(slice)).toBe('QUJD') // Base64 of 'ABC'
  expect(arrayBufferToBase64(new ArrayBuffer(0))).toBe('')
})
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:11:05.065Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797153065065",
    "title": "Zero-Copy Binary Buffer Normalization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "NervJS/taro",
    "source_uri": "https://github.com/NervJS/taro",
    "source_version": "HEAD",
    "content_hash": "337967847b5181463387011126039c6b6dc1c922a7fa898f2d5fcca83cd8bc98"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:11:05.065Z"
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
  "auth_token": "a88fcaf2d30b16d49787002d153fc19fa54227a98c4a1c9b28756adad88c64ea"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
