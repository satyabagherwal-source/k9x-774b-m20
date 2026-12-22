# Candidate Directive: [CD-X0HY] Guarded Dual-Phase Delimiter Streaming for Agentic Thinking Models

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-22T08:54:51.131Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-22T08:54:51.131Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving models equipped with explicit reasoning capabilities (`enable_thinking=True`), streaming output parsers **MUST** maintain a lookahead buffer of length $\ge L_{\text{max\_delim}} - 1$ where $L_{\text{max\_delim}}$ is the maximum character length of the closing delimiter token sequence (`</thought>`). The parser **MUST NOT** route tokens to downstream low-latency actuators (e.g., Text-to-Speech buffers or UI message displays) until the active state transitions out of the reasoning block.

**WHY**:
Streaming tokens byte-by-byte into external sinks during thinking phases causes leakage of internal chain-of-thought traces into user-visible or speech-synthesized channels. Partial emissions of `<thought` or `</thought>` occur when token boundaries split multi-byte UTF-8 or multi-character delimiters (e.g., token 1: `</`, token 2: `thought>`).

**WHEN TO APPLY**:
All edge, voice, or interactive UI pipelines integrating `Nemotron-3.5-Bolt` or similar hybrid-reasoning models with chat-template controllable reasoning flags.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
export interface StreamChunk {
  type: 'thought' | 'content';
  text: string;
}

export class SafeReasoningStreamFilter {
  private inThoughtBlock: boolean = false;
  private readonly openTag = '<thought>';
  private readonly closeTag = '</thought>';
  private buffer: string = '';
  private readonly maxTagLen: number;

  constructor(defaultThinkingState: boolean = true) {
    this.inThoughtBlock = defaultThinkingState;
    this.maxTagLen = Math.max(this.openTag.length, this.closeTag.length);
  }

  /**
   * Ingests incoming arbitrary token fragments and yields classified, safe outputs
   * guaranteed never to leak partial tags or thought content to content channels.
   */
  public *feed(token: string): Generator<StreamChunk, void, unknown> {
    this.buffer += token;

    while (this.buffer.length > 0) {
      if (this.inThoughtBlock) {
        const closeIdx = this.buffer.indexOf(this.closeTag);
        if (closeIdx !== -1) {
          // Closing delimiter fully detected
          const thoughtChunk = this.buffer.slice(0, closeIdx);
          if (thoughtChunk.length > 0) {
            yield { type: 'thought', text: thoughtChunk };
          }
          this.buffer = this.buffer.slice(closeIdx + this.closeTag.length);
          this.inThoughtBlock = false;
        } else {
          // Check if buffer ends with a potential prefix of the close tag
          const overlap = this.getMatchingPrefixLength(this.buffer, this.closeTag);

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T08:54:51.334Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797929691334",
    "title": "Guarded Dual-Phase Delimiter Streaming for Agentic Thinking Models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotron-3.5-bolt-e4b-4gb-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "91113ca1a169f1fc0d53442f7ea6409b592063e49ce2663f76a1f188dd42ec00"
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
        "Harvested/verified timestamp recorded: 2026-12-22T08:54:51.334Z"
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
  "auth_token": "bed18e9a078e8349525107bcaebd3e496bef0f05b83f6fc3a4c910aca053b24c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
