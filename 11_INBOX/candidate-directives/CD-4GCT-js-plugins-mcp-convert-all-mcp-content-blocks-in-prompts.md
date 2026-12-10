# Candidate Directive: [CD-4GCT] js/plugins/mcp): convert all MCP content blocks in prompts

<!-- PROVENANCE_START
{
  "source_repository": "genkit-ai/genkit",
  "source_url": "https://github.com/genkit-ai/genkit",
  "source_version": "872e7c26",
  "license": "Apache-2.0",
  "timestamp": "2026-12-10T05:52:38.093Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-genkit-ai-genkit",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [genkit-ai/genkit](https://github.com/genkit-ai/genkit) (Revision: `872e7c26`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-10T05:52:38.093Z`  
> **Learning ID**: `learn-github-genkit-ai-genkit`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `js/plugins/mcp/src/util/message.ts`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in genkit-ai/genkit. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1964fa28`: js/plugins/mcp): convert all MCP content blocks in prompts. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `js/plugins/mcp/src/util/message.ts`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
import type {
  ContentBlock,
  PromptMessage,
} from '@modelcontextprotocol/sdk/types.js';
 * Converts an MCP content block (`text`, `image`, `audio`, embedded `resource`,
 * or `resource_link`) into a Genkit Part.
 * - Text blocks are mapped to text parts.
 * - Image and audio blocks are mapped to media parts with base64 data URLs.
 * - Embedded resource blocks with inline `text` or `blob` are mapped to text or
 *   media parts, with `uri` (and `mimeType` for text) preserved under
 *   `metadata.mcp`; embedded resources without an inline payload fall back to a
 *   resource reference part.
 * - Resource links are mapped to resource reference parts with link metadata
 *   preserved under `metadata.mcp`.
 * - Any block annotations are preserved under `metadata.mcp.annotations`.
 * @param part The MCP content block to convert.
export function fromMcpPart(part: ContentBlock): Part {
  const annotations =
    'annotations' in part && part.annotations
      ? { annotations: part.annotations }
      : {};
  const withMcp = (out: Part, mcp: Record<string, unknown> = {}): Part => {
    const meta = { ...annotations, ...mcp };
    return Object.keys(meta).length ? { ...out, metadata: { mcp
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
import type { PromptMessage } from '@modelcontextprotocol/sdk/types.js';
 * Converts an MCP message content part (text, image, or resource) into a Genkit
 * Part.
 * - Text parts are directly mapped.
 * - Image parts are converted to Genkit media parts with a data URL.
 * - Resource parts currently result in an empty Genkit Part (further
 *   implementation may be needed).
 * @param part The MCP PromptMessage content part to convert.
export function fromMcpPart(part: PromptMessage['content']): Part {
      return { text: part.text };
      return {
        media: {
          contentType: part.mimeType,
          url: `data:${part.mimeType};base64,${part.data}`,
        },
      };
    case 'resource':
      return {
        resource: {
          uri: part.resource.uri,
        },
      };
      return {};
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1964fa28` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T05:52:38.091Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796881958091",
    "title": "js/plugins/mcp): convert all MCP content blocks in prompts",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "genkit-ai/genkit",
    "source_uri": "https://github.com/genkit-ai/genkit",
    "source_version": "HEAD",
    "content_hash": "d41940357949f7513da8895afb7ea7e8b33779cd348ac293015dee7ad568be4b"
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
        "Harvested/verified timestamp recorded: 2026-12-10T05:52:38.091Z"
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
  "auth_token": "7fc8aec592af15c95351d225449841275b1a8f4f83065389c47ab3ce01ddfd91"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
