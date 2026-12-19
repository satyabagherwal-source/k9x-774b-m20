# Candidate Directive: [CD-11XO] Dimension Zero-Byte Representation Invariant in ICO Binary Serialization

<!-- PROVENANCE_START
{
  "source_repository": "tw93/Pake",
  "source_url": "https://github.com/tw93/Pake",
  "source_version": "1e269fe3",
  "license": "GPL-3.0",
  "timestamp": "2026-12-19T08:10:59.724Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tw93-pake",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tw93/Pake](https://github.com/tw93/Pake) (Revision: `1e269fe3`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-19T08:10:59.724Z`  
> **Learning ID**: `learn-github-tw93-pake`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  const output = Buffer.alloc(headerSize + totalPayload);

  // Write ICO File Header
  output.writeUInt16LE(0, 0);                 // Reserved: must be 0
  output.writeUInt16LE(ICO_TYPE_ICON, 2);     // Resource Type: 1 for icon
  output.writeUInt16LE(count, 4);             // Image count

  let currentOffset = headerSize;
  for (let i = 0; i < count; i++) {
    const { size, png } = frames[i];
    const entryOffset = ICO_HEADER_SIZE + i * ICO_DIR_ENTRY_SIZE;
    const sizeByte = encodeIcoDimension(size);

    output.writeUInt8(sizeByte, entryOffset);           // Width
    output.writeUInt8(sizeByte, entryOffset + 1);       // Height
    output.writeUInt8(0, entryOffset + 2);              // Color count (0 if >= 8bpp)
    output.writeUInt8(0, entryOffset + 3);              // Reserved (must be 0)
    output.writeUInt16LE(1, entryOffset + 4);           // Color planes (1)
    output.writeUInt16LE(32, entryOffset + 6);          // Bits per pixel (32 for RGBA PNG)
    output.writeUInt32LE(png.length, entryOffset + 8);  // Size of image data in bytes
    output.writeUInt32LE(currentOffset, entryOffset + 12); // Offset to image data

    png.copy(output, currentOffset);
    currentOffset += png.length;
  }

  return output;
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// ANTI-PATTERN: Direct assignment of dimensions to uint8 without handling 256.
// If size is 256, writeUInt8 will throw a RangeError outside [0, 255] or silently truncate to 0
// without domain logic realizing that reading it back requires handling 0 as 256.
output.writeUInt8(size, entryOffset); // RangeError: The value of "value" is out of range. It must be >= 0 and <= 255.
```

**VERIFICATION METHOD**:
Execute roundtrip buffer tests validating that a 256x256 image correctly serializes `0x00` to the byte buffer and parses back as `256`:
```typescript
import { test, expect } from 'vitest';

test('ICO dimension encoding and decoding roundtrip at 256px', () => {
  const dummyPng = Buffer.from([0x89, 0x50, 0x4e, 0x47, 0x0d, 0x0a, 0x1a, 0x0a]);
  const icoBuffer = buildIcoFromPngBuffers([{ size: 256, png: dummyPng }]);

  // Byte 6 is the width of entry 0, Byte 7 is the height
  expect(icoBuffer.readUInt8(6)).toBe(0);
  expect(icoBuffer.readUInt8(7)).toBe(0);

  // When decoded back through the reading logic
  const decodedWidth = decodeIcoDimension(icoBuffer.readUInt8(6));
  const decodedHeight = decodeIcoDimension(icoBuffer.readUInt8(7));
  expect(decodedWidth).toBe(256);
  expect(decodedHeight).toBe(256);
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:10:59.723Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797667859723",
    "title": "Dimension Zero-Byte Representation Invariant in ICO Binary Serialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tw93/Pake",
    "source_uri": "https://github.com/tw93/Pake",
    "source_version": "HEAD",
    "content_hash": "d299832fe33fa1178a90ac8c653b41c2f89425880f81f2efaaa5038f3f206b6e"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:10:59.723Z"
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
  "auth_token": "ef2648b7034a5dcc9db520e1ca3db4338a1c8dbd6cd9751d9c3c69e4520e980c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
