# Candidate Directive: [CD-NWPP] Strict Causal Index Slicing for Target Token Pooling

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-clip-vit-base-patch32-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T05:15:06.801Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-clip-vit-base-patch32-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T05:15:06.801Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In sequence encoders where sentence-level representations are bound to terminal tokens (`[EOS]`) rather than initial sentinel tokens (`[CLS]`), extract embeddings MUST index via the exact tensor index of `argmax(input_ids == eos_token_id)` per sequence, or via the explicitly padded sequence length minus one. Systems MUST NOT slice at `[-1]` or hardcode static sequence dimensions when dynamic padding is active.

**WHY**:
When sequences are dynamically padded to batch lengths (or up to $77$), right-padding appends `<|endoftext|>` tokens or zeros. Slicing at `hidden_states[:, -1, :]` selects the final padding token rather than the actual linguistic termination boundary if padding differs, or fails to differentiate the intentional `[EOS]` marker from trailing pad tokens. Furthermore, static slicing at `hidden_states[:, 76, :]` introduces corrupt noise if sentences are shorter than $77$ and padded with arbitrary indices.

**WHEN TO APPLY**:
Autoregressive or causal encoders adapted for sequence pooling (e.g., CLIP Text Transformer, GPT-style embedding heads).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def extract_clip_text_pooled_embedding(
    hidden_states: torch.Tensor,
    input_ids: torch.Tensor,
    eos_token_id: int
) -> torch.Tensor:
    """
    Extracts the hidden state at the position of the EOS token for each batch element.
    
    hidden_states: shape (batch_size, seq_len, hidden_dim)
    input_ids: shape (batch_size, seq_len)
    """
    # Invariant: Locate index of eos_token_id for each sequence in batch
    # Handles dynamic length where EOS is not at index 76
    is_eos = (input_ids == eos_token_id)
    
    # Invariant check: Ensure every batch row contains at least one EOS token
    if not torch.all(is_eos.any(dim=-1)):
        raise ValueError("Malformed input: Batch element missing required EOS token boundary.")

    # argmax returns the first occurrence index of the maximum value (True)
    eos_indices = is_eos.int().argmax(dim=-1) # shape: (batch_size,)

    batch_indices = torch.arange(hidden_states.size(0), device=hidden_states.device)
    pooled_output = hidden_states[batch_indices, eos_indices] # shape: (batch_size, hidden_dim)
    return pooled_output
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly taking index -1 or fixed index 76
def buggy_pool_embedding(hidden_states, input_ids):
    # BUG: If batch is padded with pad_token_id=0 past EOS, this selects the PAD token!
    return hidden_states[:, -1, :]

def buggy_fixed_index_pool(hidden_states):
    # BUG: If sequence length was dynamically truncated to 32, index 76 causes IndexError.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T05:15:06.973Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797052506973",
    "title": "Strict Causal Index Slicing for Target Token Pooling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-clip-vit-base-patch32-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a91fa72ec42d8de59da210a086360cfb94e77fd0672a7dafed63ea446f5e74bb"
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
        "Harvested/verified timestamp recorded: 2026-12-12T05:15:06.973Z"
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
  "auth_token": "bee79b2d2fd0a25adcd871b1b39aeddf5fa285de499c665d854d9c144e497e6a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
