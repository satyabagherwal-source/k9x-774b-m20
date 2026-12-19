# Candidate Directive: [CD-20TU] Dimension Zero-Byte Representation Invariant in ICO Binary Serialization

<!-- PROVENANCE_START
{
  "source_repository": "tw93-pake-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:11:44.737Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tw93-pake-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93-pake-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:11:44.737Z`  
> **Learning ID**: `LEARN-EVO-tw93-pake-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When parsing, building, or re-ordering Windows ICO icon directory structures in memory buffers, any entry representing an icon width or height of 256 pixels MUST serialize its corresponding 8-bit `width` and `height` header fields as `0x00` (`0`), and MUST decode an 8-bit value of `0` back to `256` in the domain logic.

**WHY**:
The Microsoft Windows ICO specification designates an 8-bit unsigned integer (range 0–255) for the image directory width and height fields. Because 256 exceeds the storage capacity of an unsigned 8-bit byte (`UINT8`), the specification explicitly mandates that `0` denotes a dimension of 256 pixels. Failing to decode `0` as `256` results in calculation failures during icon ranking, invalid aspect ratio calculations, or sorting crashes. Conversely, failing to encode `256` as `0` leads to integer truncation (where `256 & 0xFF == 0`), which may produce corrupted headers if written through unsafe arithmetic or validation layers.

**WHEN TO APPLY**:
Low-level asset parsers, build scripts, desktop compilation pipelines, and cross-platform binary format converters manipulating `.ico` files directly via binary byte streams.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Canonical ICO Constants
export const ICO_HEADER_SIZE = 6;
export const ICO_DIR_ENTRY_SIZE = 16;
export const ICO_TYPE_ICON = 1;

export interface IcoDirectoryEntry {
  index: number;
  width: number;
  height: number;
  bitCount: number;
  bytesInRes: number;
  imageOffset: number;
  directory: Buffer;
  data: Buffer;
}

/**
 * Decodes Windows ICO 8-bit dimension bytes into logical pixel values.
 * In the Windows ICO specification, a byte value of 0 indicates a width/height of 256px.
 */
export function decodeIcoDimension(value: number): number {
  return value === 0 ? 256 : value;
}

/**
 * Encodes logical pixel dimensions into the ICO directory 8-bit field.
 * Any dimension >= 256 must be serialized as 0x00.
 */
export function encodeIcoDimension(dimension: number): number {
  return dimension >= 256 ? 0 : (dimension & 0xff);
}

export function buildIcoFromPngBuffers(
  frames: Array<{ size: number; png: Buffer }>
): Buffer {
  const count = frames.length;
  const headerSize = ICO_HEADER_SIZE + count * ICO_DIR_ENTRY_SIZE;
  const totalPayload = frames.reduce((acc, f) => acc + f.png.length, 0);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:11:44.946Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797667904946",
    "title": "Dimension Zero-Byte Representation Invariant in ICO Binary Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93-pake-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ffd1c9f0b98a850422607a908b9b3008a8245cd72b87e7c8bb476163abb47447"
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
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-19T08:11:44.946Z"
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
  "auth_token": "1b51e0f080dc793be38f47df20b51368832bc6e29abd8e7daf13d08b6a41f5a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
