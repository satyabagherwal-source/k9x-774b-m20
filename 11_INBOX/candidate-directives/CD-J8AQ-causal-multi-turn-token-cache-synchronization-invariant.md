# Candidate Directive: [CD-J8AQ] Causal Multi-Turn Token Cache Synchronization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T10:39:26.964Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-2-7b-chat-hf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T10:39:26.964Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning LLaMA-2 with autoregressive KV-caching, the inference engine MUST enforce that the attention mask and position IDs match the absolute chronological index of the sequence, and MUST NOT apply padding on the right during batched generation if the cache relies on contiguous memory layout.

**WHY**:
Right-padded causal batches produce divergent past-key-value tensor lengths per batch item. During autoregressive decoding, unmasked padding tokens are inadvertently attended to if cache indices are shifted naively, leading to cross-talk between batch items, corruption of the softmax normalization denominator, and silent hallucinatory degradation.

**WHEN TO APPLY**:
Batched LLM serving frameworks, continuous batching orchestrators, and custom PyTorch generation loops.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def prepare_causal_batched_inputs(tokenizer, prompt_list: list[str], device: torch.device):
    """
    Enforces left-padding invariant for batched causal inference with past_key_values.
    """
    # LLaMA-2 tokenizer default padding side must be LEFT during generation
    tokenizer.padding_side = "left"
    if tokenizer.pad_token is None:
        tokenizer.pad_token = tokenizer.unk_token
        
    encoded = tokenizer(
        prompt_list,
        padding=True,
        return_tensors="pt"
    ).to(device)
    
    # Calculate position IDs explicitly accounting for left padding
    attention_mask = encoded["attention_mask"]
    position_ids = attention_mask.long().cumsum(-1) - 1
    position_ids.masked_fill_(attention_mask == 0, 0)
    
    return {
        "input_ids": encoded["input_ids"],
        "attention_mask": attention_mask,
        "position_ids": position_ids
    }
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Using default right-padding during autoregressive batch generation
tokenizer.padding_side = "right"
inputs = tokenizer(prompts, padding=True, return_tensors="pt")
# During generation, new tokens append to the right, placing pad tokens directly 
# in the middle of active attention receptive fields!
outputs = model.generate(**inputs)
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T10:39:27.169Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798108767169",
    "title": "Causal Multi-Turn Token Cache Synchronization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "18628e7c2873f742662cd1bb8bc8b307d845374a678c347c4232f733800674f4"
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:39:27.169Z"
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
  "auth_token": "fb19503d133bcccaf60d25e970c1969e0fb18a93ba3591dcf1119fd2902b27b0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
