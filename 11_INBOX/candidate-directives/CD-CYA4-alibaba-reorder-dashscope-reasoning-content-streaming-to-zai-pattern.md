# Candidate Directive: [CD-CYA4] Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern

<!-- PROVENANCE_START
{
  "source_repository": "neuron-core-neuron-ai-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T07:20:55.007Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-neuron-core-neuron-ai-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuron-core-neuron-ai-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T07:20:55.007Z`  
> **Learning ID**: `LEARN-EVO-neuron-core-neuron-ai-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/Providers/Alibaba/DashScopeOpenAI.php`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in neuron-core/neuron-ai. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `19fcb244`: Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing PHP data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/Providers/Alibaba/DashScopeOpenAI.php`.

**VERIFIED IMPLEMENTATION PATTERN**:
```php
// Verified production-grade fix pattern:
use NeuronAI\Chat\Messages\ContentBlocks\TextContent;
use NeuronAI\Chat\Messages\Stream\Chunks\TextChunk;
     * DashScope thinking models stream reasoning and answer side by side in every delta,
     * with the inactive field carried as an empty string. Reasoning goes first so that
     * the reasoning block stays ahead of the answer's text block in the final message.
     * Content deltas with an empty string are skipped — they otherwise yield empty
     * TextChunks and accumulate empty text blocks that DashScope would echo back on
     * the next request as {"type":"text","text":""}.
     * @return Generator<\NeuronAI\Chat\Messages\Stream\Chunks\StreamChunk>
        $reasoning = $choice['delta']['reasoning_content'] ?? '';
        if ($reasoning !== '') {
            // Index -1 keeps reasoning ahead of the answer's text block
            $this->streamState->updateContentBlock(-1, new ReasoningContent($reasoning));
            yield new ReasoningChunk($this->streamState->messageId(), $reasoning);
        }
        $content = $choice['delta']['content'] ?? null;
        if ($content !== null && $content !== '') {
            $this->streamState->updateContentBlock($choice['index'
```

**NEGATIVE CONSTRAINT**:
```php
// Induced defect failure mode:
     * Process DashScope-specific delta content for tool calls (reasoning_content).
     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
     * @return Generator
     */
    protected function processToolCallDelta(array $choice): Generator
    {
        yield from parent::processToolCallDelta($choice);

        if (isset($choice['delta']['reasoning_content'])) {
            $reasoningContent = $choice['delta']['reasoning_content'];

            $this->streamState->accumulateMetadata('reasoning_content', $reasoningContent);
            $this->streamState->updateContentBlock(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T07:20:55.180Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797492055180",
    "title": "Alibaba): reorder DashScope reasoning/content streaming to ZAI pattern",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "neuron-core-neuron-ai-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "eb874b1198f9b648b8daf48ac3aa2eaf5f00d88f9997d3723d6517a523fe6b19"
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
        "Harvested/verified timestamp recorded: 2026-12-17T07:20:55.180Z"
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
  "auth_token": "f21e198a69b2bed2ba044c0b37a38ff8950cdd4b039707fd2dba73d9bd22ba07"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
