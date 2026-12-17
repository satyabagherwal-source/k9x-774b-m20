# Candidate Directive: [CD-CS9Q] reorder DashScope reasoning/content streaming to ZAI pattern

<!-- PROVENANCE_START
{
  "source_repository": "neuron-core/neuron-ai",
  "source_url": "https://github.com/neuron-core/neuron-ai",
  "source_version": "8047e758",
  "license": "MIT",
  "timestamp": "2026-12-17T07:20:47.390Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-neuron-core-neuron-ai",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [neuron-core/neuron-ai](https://github.com/neuron-core/neuron-ai) (Revision: `8047e758`).  
> **License**: MIT | **Timestamp**: `2026-12-17T07:20:47.390Z`  
> **Learning ID**: `learn-github-neuron-core-neuron-ai`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                -1,
                new ReasoningContent($reasoningContent)
            );

            if ($reasoningContent !== '') {
                yield new ReasoningChunk($this->streamState->messageId(), $reasoningContent);
            }
        }
    }

    /**
     * Process DashScope-specific delta content for assistant messages (reasoning_content).
     * Accumulates metadata and yields ReasoningChunk for real-time streaming.
     *
     * @return Generator
        // Process the formal answer (content) first — this is the parent behaviour.
        // DashScope always sends bo
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `19fcb244` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T07:20:47.388Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797492047388",
    "title": "reorder DashScope reasoning/content streaming to ZAI pattern",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "neuron-core/neuron-ai",
    "source_uri": "https://github.com/neuron-core/neuron-ai",
    "source_version": "HEAD",
    "content_hash": "fbf5c91bc3e71ffbe120f5407229fa2843efee158c2923a0f07723d067875097"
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
        "Harvested/verified timestamp recorded: 2026-12-17T07:20:47.388Z"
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
  "auth_token": "ab94e7ba3931c4500ad6f6c60db005640e73e97726c0fefab28f01c040a98709"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
