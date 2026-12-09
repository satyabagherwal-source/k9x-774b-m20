# Candidate Directive: [CD-PZ52] Asymmetric Pad/BOS Token Disjoint Initialization Guard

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
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring generation parameters for conditional generation models where `pad_token_id` defaults to `null` or is aliased to `bos_token_id` (as in `config.json: pad_token_id: null` and `generation_config.json: pad_token_id: 248044`), batched inference harnesses MUST explicitly decouple `pad_token_id` from functional tokens (`bos_token_id: 248044`, `eos_token_id: 248046`) by asserting a dedicated non-semantic padding token or forcing left-padding with strict attention masking (`attention_mask == 0`). Under no circumstance may an inference engine run batched autoregression where masked pad tokens contribute to recurrent linear attention convolution states.

**WHY**:
In standard transformers, causal masking stops attention to padding tokens. However, in linear attention layers with 1D depthwise convolutions (`linear_conv_kernel_dim: 4`), left-padded tokens are shifted into the temporal convolution buffer. If `pad_token_id == bos_token_id`, the initial temporal window will ingest active token activations, permanently corrupting the state vector for the first $K-1$ valid tokens of the true sequence.

**WHEN TO APPLY**:
All batched inference implementations using hybrid convolution-attention models (Qwen 3.5, Mamba, RWKV, Griffin).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from transformers import PreTrainedTokenizer
import torch

def sanitize_batch_attention_inputs(
    tokenizer: PreTrainedTokenizer,
    batch_encodings: dict,
    pad_token_id_fallback: int = 248044
) -> dict:
    """
    Guarantees strict isolation of padding tokens from SSM temporal conv buffers.
    """
    input_ids = batch_encodings["input_ids"]
    attention_mask = batch_encodings["attention_mask"]
    
    # 1. Assert tokenizer pad token integrity
    if tokenizer.pad_token_id is None:
        tokenizer.pad_token_id = pad_token_id_fallback
        
    # 2. Validate attention_mask is strictly 0 on all padding positions
    pad_positions = (input_ids == tokenizer.pad_token_id)
    if attention_mask is not None:
        # Enforce zero mask on pad positions regardless of upstream tokenizer output
        attention_mask = attention_mask.masked_fill(pad_positions, 0)
    else:
        attention_mask = (~pad_positions).long()
        
    # 3. For left-padded inputs in causal linear convolution, zero out raw embeddings
    # to prevent convolution buffer corruption
    return {
        "input_ids": input_ids,
        "attention_mask": attention_mask
    }
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly trusting default generation config with aliased pad/bos token
model.generate(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:09:39.494Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796807379494",
    "title": "Asymmetric Pad/BOS Token Disjoint Initialization Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-cloudflare-clairic-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "65b94c86c29dfd60d9104b1275ca73f4d86c6104779d5873356ec9c0831d1e57"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:09:39.494Z"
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
  "auth_token": "bdcd5c7427e8e26b7254ecffaf4993b7be14ecdf859ea8fb7835292546e45aef"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
