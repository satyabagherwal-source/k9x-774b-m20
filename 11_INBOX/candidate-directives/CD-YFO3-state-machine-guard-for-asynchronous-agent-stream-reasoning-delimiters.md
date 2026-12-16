# Candidate Directive: [CD-YFO3] State-Machine Guard for Asynchronous Agent Stream Reasoning Delimiters

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-flint-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T09:13:55.752Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-flint-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-flint-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T09:13:55.752Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-flint-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or rendering reasoning models (such as Flint) that emit structured deliberative traces (e.g., `<think>...</think>`), the client-side streaming reader **MUST NOT** perform string search or regex substitution over non-delimited raw chunk buffers. The stream processor **MUST** maintain a deterministic token-lookahead Finite State Machine (FSM) that stores incomplete multi-character boundary markers in a lookahead buffer.

**WHY**:
Model inference over Server-Sent Events (SSE) or WebSockets splits token boundaries arbitrarily across TCP packets and chunk boundaries. A tag such as `</think>` can arrive fragmented as `["</thi", "nk>"]`. Regex matching or single-chunk string replacing against fragmented chunks fails to recognize the tag, leaking raw internal thought chains into user viewports, or parsing code blocks erroneously, corrupting multi-turn agent tool execution.

**WHEN TO APPLY**:
Desktop agent GUIs (e.g., Unsloth Desktop), terminal runners, middleware proxies, and tool-dispatch loops consuming streaming LLM inference.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Production-grade Deterministic Chunk-Boundary Lookahead Stream Parser
export enum StreamMode {
  THINKING,
  CONTENT
}

export class AgentThinkingStreamDecoder {
  private static readonly OPEN_TAG = "<think>";
  private static readonly CLOSE_TAG = "</think>";
  private static readonly MAX_TAG_LEN = 8; // Length of longest delimiter + safety margin

  private mode: StreamMode = StreamMode.CONTENT;
  private pendingBuffer: string = "";

  public processChunk(
    chunk: string, 
    onThought: (text: string) => void, 
    onContent: (text: string) => void
  ): void {
    let cursor = 0;
    this.pendingBuffer += chunk;

    while (cursor < this.pendingBuffer.length) {
      if (this.mode === StreamMode.CONTENT) {
        const openIdx = this.pendingBuffer.indexOf(AgentThinkingStreamDecoder.OPEN_TAG, cursor);
        if (openIdx !== -1) {
          // Flush content leading up to <think>
          if (openIdx > cursor) {
            onContent(this.pendingBuffer.slice(cursor, openIdx));
          }
          cursor = openIdx + AgentThinkingStreamDecoder.OPEN_TAG.length;
          this.mode = StreamMode.THINKING;
        } else {
          // Check if the trailing suffix could be a partial prefix of <think>
          const safeFlushLimit = this.calculateSafeFlushLimit(
            this.pendingBuffer, 
            cursor, 
            AgentThinkingStreamDecoder.OPEN_TAG

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T09:13:55.923Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797412435923",
    "title": "State-Machine Guard for Asynchronous Agent Stream Reasoning Delimiters",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-flint-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c16fdd16d1fe489dd604e72a9657af8cd502c34996f7ba76800c0cbe672d970f"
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
        "Harvested/verified timestamp recorded: 2026-12-16T09:13:55.923Z"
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
  "auth_token": "4a82d67383aa7a7ed33318f508440b261c1266ad00333557a5eea81de9af9254"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
