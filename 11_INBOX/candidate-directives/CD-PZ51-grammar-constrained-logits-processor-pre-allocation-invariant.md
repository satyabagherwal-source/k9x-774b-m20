# Candidate Directive: [CD-PZ51] Grammar-Constrained Logits Processor Pre-Allocation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-cloudflare-clairic-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:09:39.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-cloudflare-clairic-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-cloudflare-clairic-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:09:39.348Z`  
> **Learning ID**: `LEARN-EVO-hf-cloudflare-clairic-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving schema-constrained generation via external grammars (e.g., `xgrammar`, `outlines`, `llguidance`), the inference pipeline MUST compile the schema into an immutable Grammar Matcher before invoking model forward passes, and MUST pass the matcher instance directly into the token decoding loop. The engine MUST NOT recompile or deserialize JSON-Schema definitions inside the token generation step or within multi-turn iteration loops.

**WHY**:
Compiling JSON Schema or context-free grammars to deterministic finite automata (DFA/FSA) has super-linear algorithmic complexity relative to schema nesting depth ($O(S \cdot |\Sigma|)$ where $S$ is state count and $\Sigma$ is the active vocabulary size, here $V \ge 248,046$). Re-instantiating the grammar during token-generation steps stalls the GPU engine, introducing high inference jitter (hundreds of milliseconds of CPU host starvation) and triggering CUDA kernel synchronization timeouts.

**WHEN TO APPLY**:
Apply to any structured extraction inference engine, OpenAI-compatible JSON-mode proxy, or local LLM deployment enforcing JSON/Pydantic validation schemas.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Any, Dict
import torch
from transformers import LogitsProcessor, LogitsProcessorList, PreTrainedModel, PreTrainedTokenizer
import xgrammar as xgr

class CompiledGrammarLogitsProcessor(LogitsProcessor):
    """
    Pre-compiles structural schema into an execution-ready xgrammar matcher
    prior to entering autoregressive decoding.
    """
    def __init__(self, schema_json_str: str, tokenizer_info: xgr.TokenizerInfo):
        # Compile upfront once; DO NOT compile inside __call__
        self.compiler = xgr.GrammarCompiler(tokenizer_info)
        self.compiled_grammar = self.compiler.compile_json_schema(schema_json_str)
        self.matcher = xgr.GrammarMatcher(self.compiled_grammar)

    def __call__(self, input_ids: torch.LongTensor, scores: torch.FloatTensor) -> torch.FloatTensor:
        # scores shape: [batch_size, vocab_size]
        batch_size = scores.shape[0]
        for b in range(batch_size):
            # Extract last generated token if generation has started
            if input_ids.shape[-1] > 0:
                last_token = input_ids[b, -1].item()
                if not self.matcher.accept_token(last_token):
                    # Invariant violation recovery: rollback state or signal catastrophic branch
                    pass
            
            # Retrieve bitmask of valid next tokens from DFA
            mask = self.matcher.get_token_bitmask()
            # Apply rejection directly in-place without dynamic tensor allocations
            scores[b].masked_fill_(~mask, float("-inf"))
            
        return scores

def execute_constrained_generation(
    model: PreTrainedModel,
    tokenizer: PreTrainedTokenizer,
    prompt_ids: torch.Tensor,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:09:39.492Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807379492",
    "title": "Grammar-Constrained Logits Processor Pre-Allocation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cloudflare-clairic-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "61ec5283f2723e64465879e581d81c9d2eb431a7f62a988dae04ad00a632199e"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:09:39.492Z"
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
  "auth_token": "f93da2b2a2b7f9af318b311211c43ffd530ebe5eb5f85b56d19dbf326a00cceb"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
