# Candidate Directive: [CD-F3W8] Multi-Byte Unicode Boundary Preservation in Byte-Budgeted Truncations

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz/opencode-mem",
  "source_url": "https://github.com/tickernelz/opencode-mem",
  "source_version": "6befa228",
  "license": "MIT",
  "timestamp": "2026-12-29T08:38:37.688Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tickernelz-opencode-mem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem) (Revision: `6befa228`).  
> **License**: MIT | **Timestamp**: `2026-12-29T08:38:37.688Z`  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  for (let i = 1; i <= 24; i++) {
    const sliced = sliceUtf8Bytes(input, 0, i);
    expect(sliced).not.toContain("\uFFFD");
  }
});
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-29T08:38:37.687Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798533517687",
    "title": "Multi-Byte Unicode Boundary Preservation in Byte-Budgeted Truncations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz/opencode-mem",
    "source_uri": "https://github.com/tickernelz/opencode-mem",
    "source_version": "HEAD",
    "content_hash": "60cfb385badb3873ee8a5e39eb59f8d9b7cde6151fa51efaafb0a75681099bf7"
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
        "Harvested/verified timestamp recorded: 2026-12-29T08:38:37.687Z"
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
  "auth_token": "84e14f6e9f5441e29997be25630fd9153d131ca7d4684a2b57957d5d560e117c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
