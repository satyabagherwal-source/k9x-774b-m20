# Candidate Directive: [CD-FBVJ] Multi-Byte Unicode Boundary Preservation in Byte-Budgeted Truncations

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz-opencode-mem-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-29T08:38:47.777Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-tickernelz-opencode-mem-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz-opencode-mem-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-29T08:38:47.777Z`  
> **Learning ID**: `LEARN-EVO-tickernelz-opencode-mem-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**: String truncations constrained by absolute byte limits (e.g., token limits, database column widths, context windows) MUST NOT be calculated using `String.prototype.slice()` or `Buffer.subarray()` without evaluating UTF-8 continuation byte masks. Truncation operations MUST inspect continuation markers (`(byte & 0xC0) === 0x80`) and advance or retreat pointers to preserve the integrity of multi-byte codepoint sequences.

**WHY**: In UTF-8, characters occupy 1 to 4 bytes. Slicing raw bytes at an arbitrary boundary can bisect a 2-, 3-, or 4-byte sequence. Passing malformed byte sequences to `TextDecoder` or LLM context decoders introduces replacement characters (`\uFFFD`), causes syntax corruption in ingested code snippets, and breaks downstream JSON/tool-call parsers.

**WHEN TO APPLY**: Any text pre-processor preparing context injections, prompt summaries, vector payloads, or database storage where inputs may contain emojis, CJK text, or mathematical notation.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
const encoder = new TextEncoder();
const decoder = new TextDecoder();

export function sliceUtf8Bytes(text: string, start: number, end?: number): string {
  const bytes = encoder.encode(text);
  let from = Math.max(0, Math.min(start, bytes.length));
  let to = Math.min(bytes.length, end ?? bytes.length);
  if (to <= from) return "";

  // Advance 'from' if it points inside a continuation byte (0b10xxxxxx)
  while (from < to && (bytes[from]! & 0xc0) === 0x80) {
    from++;
  }

  // Decrement 'to' if it falls inside a continuation byte
  while (to > from && (bytes[to]! & 0xc0) === 0x80) {
    to--;
  }

  return decoder.decode(bytes.subarray(from, to));
}
```

**NEGATIVE CONSTRAINT**:
```typescript
// Naive byte-length slicing that causes Unicode corruption
export function unsafeTruncateBytes(text: string, maxBytes: number): string {
  const buf = Buffer.from(text, "utf-8");
  // If maxBytes lands in the middle of a 3-byte CJK character,
  // buf.subarray returns an invalid UTF-8 sequence, producing '\uFFFD'
  return buf.subarray(0, maxBytes).toString("utf-8"); 
}
```

**VERIFICATION METHOD**:
Test with known 3-byte and 4-byte UTF-8 sequences (e.g., `Hello, 世界 🚀`):
```typescript
import { expect, test } from "bun:test";

test("sliceUtf8Bytes never generates replacement characters", () => {
  const input = "你好，世界！🚀";

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:48.031Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533528031",
    "title": "Multi-Byte Unicode Boundary Preservation in Byte-Budgeted Truncations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz-opencode-mem-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ff5073f53b61a4cbc4b5782504ad16fd7110369fef3b81176e6fe3514a5a1109"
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:48.031Z"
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
  "auth_token": "c1fe27a30c4f12317b8eee8228f071cba52ffd32144029ee5f4d45bcbed62fa2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
