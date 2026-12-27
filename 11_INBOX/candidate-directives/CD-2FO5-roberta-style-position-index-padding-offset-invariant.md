# Candidate Directive: [CD-2FO5] RoBERTa-Style Position Index Padding Offset Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-facebookai-xlm-roberta-base-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T11:41:23.125Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-facebookai-xlm-roberta-base-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-facebookai-xlm-roberta-base-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T11:41:23.125Z`  
> **Learning ID**: `LEARN-EVO-hf-facebookai-xlm-roberta-base-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing or slicing position embeddings for any RoBERTa-derived architecture where `pad_token_id` is defined and `max_position_embeddings = model_max_length + pad_token_id + 1`, position IDs MUST be offset by adding `(pad_token_id + 1)` to non-padding positions, and MUST be explicitly masked to `pad_token_id` (or zeroed out) at padding positions. A naive 0-indexed arange `[0, seq_len - 1]` MUST NOT be passed directly into the embedding table.

**WHY**:
In Fairseq/RoBERTa implementations, token index `0` represents the reserved offset, `1` represents `pad_token_id`, and `2` corresponds to the first logical sequence position (index `0`). If position indices are generated starting at `0`, the model queries the uninitialized or offset-skewed vectors at indices `0` and `1`, causing cross-attention misalignment, severe degradation of early-token representations, and unrecoverable perplexity degradation in downstream token classification.

**WHEN TO APPLY**:
Applies to all PyTorch/JAX/ONNX implementations, custom export pipelines, TensorRT plugins, and C++ inference engines handling architectures with `model_type == "xlm-roberta"` or `model_type == "roberta"`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def create_position_ids_from_input_ids(
    input_ids: torch.Tensor, 
    padding_idx: int = 1
) -> torch.Tensor:
    """
    Computes position IDs with RoBERTa-compliant offset (+ padding_idx + 1).
    Padding tokens receive padding_idx as their position ID.
    
    Args:
        input_ids: LongTensor of shape [batch_size, seq_len]
        padding_idx: ID of the padding token (default 1 for XLM-RoBERTa)
    Returns:
        position_ids: LongTensor of shape [batch_size, seq_len] with values in [2, max_len + 1]
    """
    # Create mask: 1 for tokens, 0 for pad
    mask = input_ids.ne(padding_idx).int()
    
    # Cumulative sum creates incremental positions: 1, 2, 3...
    incremental_indices = torch.cumsum(mask, dim=1).type_as(mask) * mask
    
    # Offset by padding_idx: tokens start at padding_idx + 1 (= 2)
    position_ids = incremental_indices.long() + padding_idx
    
    # Re-mask padding tokens to padding_idx
    position_ids = position_ids.masked_fill(input_ids.eq(padding_idx), padding_idx)
    return position_ids

# Invariant Verification Assertions
input_ids = torch.tensor([[0, 54543, 3525, 2, 1, 1]], dtype=torch.long)
pos_ids = create_position_ids_from_input_ids(input_ids, padding_idx=1)
# Tokens: 0 (<s>), 54543 (fashion), 3525 (new), 2 (</s>), 1 (<pad>), 1 (<pad>)
# Expected position IDs: [2, 3, 4, 5, 1, 1]
assert pos_ids.tolist() == [[2, 3, 4, 5, 1, 1]], f"Malformed position IDs: {pos_ids}"
assert pos_ids.max().item() < 514, "Position index overflow beyond max_position_embeddings"
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T11:41:23.284Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798371683284",
    "title": "RoBERTa-Style Position Index Padding Offset Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-facebookai-xlm-roberta-base-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "389d9d6e7714f05878c9dfff91e53264ffd52a2f4dc13fb14f44e603173a23a8"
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
        "Harvested/verified timestamp recorded: 2026-12-27T11:41:23.284Z"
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
  "auth_token": "05c021e7917f02da83779db6c86b81c81ce2ce266180746e7c8e5c84783e80e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
