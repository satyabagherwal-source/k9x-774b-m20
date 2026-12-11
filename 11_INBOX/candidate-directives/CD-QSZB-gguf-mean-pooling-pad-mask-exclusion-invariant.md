# Candidate Directive: [CD-QSZB] GGUF Mean Pooling Pad-Mask Exclusion Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-embeddinggemma-2-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T09:13:38.455Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-embeddinggemma-2-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-embeddinggemma-2-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T09:13:38.455Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-embeddinggemma-2-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When extracting sentence or document embeddings from GGUF transformer backbones via `llama.cpp` or GGML execution graphs, token pooling operations (mean pooling or attention pooling) MUST explicitly mask out pad tokens (`pad_id`) and structural sequence delimiters prior to calculating the denominator scalar. The denominator MUST equal the exact non-padding token count, NOT the allocated sequence length.

**WHY**:
In generative text models, padding tokens are ignored downstream via causal masking. However, in embedding models, token embeddings are pooled into a single vector. If an engine executes mean pooling over an unmasked GGUF output buffer of length $L$ where sequence length is $S < L$, the denominator divides by $L$, severely attenuating the signal with zeroed or garbage uninitialized pad vectors. Even if padding vectors are zero-filled, dividing by $L$ rather than $S$ introduces a variable-magnitude artificial dilution dependent solely on batch padding length rather than semantic content.

**WHEN TO APPLY**:
C++, Python, or Rust embedding extraction engines binding to `llama.cpp` (`llama_tokenize`, `llama_decode`, `llama_get_embeddings_ith`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

def mean_pool_gguf_token_embeddings(
    token_embeddings: np.ndarray, 
    attention_mask: np.ndarray
) -> np.ndarray:
    """
    Computes precise mean pooling by masking padded tokens.
    
    token_embeddings: Shape (batch_size, seq_len, hidden_dim)
    attention_mask:   Shape (batch_size, seq_len), 1 for valid, 0 for pad
    """
    assert token_embeddings.ndim == 3, f"Expected 3D tensor, got {token_embeddings.ndim}"
    assert attention_mask.ndim == 2, f"Expected 2D tensor, got {attention_mask.ndim}"
    assert token_embeddings.shape[:2] == attention_mask.shape, "Shape mismatch between tokens and mask"

    # Expand mask to match feature dimension: (batch_size, seq_len, 1)
    expanded_mask = np.expand_dims(attention_mask, axis=-1).astype(np.float32)
    
    # Zero out padded token vectors explicitly
    masked_embeddings = token_embeddings * expanded_mask
    
    # Calculate exact non-padded token count per sequence (clamped to 1.0 to prevent 0/0 NaN)
    sum_tokens = np.sum(masked_embeddings, axis=1)
    sum_mask = np.clip(np.sum(expanded_mask, axis=1), a_min=1e-9, a_max=None)
    
    # Return true mean representation
    return sum_tokens / sum_mask
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct arithmetic mean over the temporal dimension
def bad_mean_pool(token_embeddings: np.ndarray) -> np.ndarray:
    # BROKEN: Pad tokens actively corrupt the semantic centroid
    return np.mean(token_embeddings, axis=1)
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:13:38.615Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980418615",
    "title": "GGUF Mean Pooling Pad-Mask Exclusion Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-embeddinggemma-2-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "af11db36cad9ff840407412a9124e60603db2d669719136f41ff574d7bced8ba"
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:13:38.615Z"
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
  "auth_token": "b508e57c44199b48d3e955ecfc47b3bbb1039f4695b04e1f1aaa807cffc45e1e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
