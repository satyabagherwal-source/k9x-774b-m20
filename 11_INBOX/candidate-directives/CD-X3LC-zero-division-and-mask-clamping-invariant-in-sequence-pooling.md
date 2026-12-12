# Candidate Directive: [CD-X3LC] Zero-Division and Mask Clamping Invariant in Sequence Pooling

<!-- PROVENANCE_START
{
  "source_repository": "hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T08:10:13.293Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T08:10:13.293Z`  
> **Learning ID**: `LEARN-EVO-hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When reducing variable-length token embeddings via attention masks, systems MUST cast the binary attention mask to a floating-point tensor, compute sequence-wise element products, and clamp the sequence summation denominator with a non-zero epsilon ($\epsilon \ge 1\mathrm{e}{-9}$). Systems MUST NOT perform unqualified tensor divisions (`sum / mask.sum()`) or use unmasked reductions (`tensor.mean(dim=1)`).

**WHY**:
In production batch inference, padded batches frequently encounter sequences containing zero valid tokens (e.g., empty string inputs or inputs where all tokens are stripped by preprocessing). An unclamped denominator results in $0 / 0 \to \text{NaN}$. Due to downstream IEEE 754 floating-point propagation, a single $\text{NaN}$ in an embedding vector pollutes approximate nearest neighbor (ANN) index partitions (HNSW graphs, IVF centroids), corrupting search spaces and failing cosine similarity computations.

**WHEN TO APPLY**:
Apply in all transformer-based sentence pooling implementations, custom PyTorch/TensorFlow feature extraction pipelines, ONNX graph export scripts, and TensorRT plugin kernels across any NLP/multimodal embedding architecture.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def mean_pooling_safe(model_output: tuple[torch.Tensor, ...], attention_mask: torch.Tensor) -> torch.Tensor:
    """
    Computes masked mean pooling across token representations with strict IEEE 754 guards.
    
    Args:
        model_output: Tuple containing token embeddings at index 0. Shape: (B, L, D)
        attention_mask: Binary mask where 1 indicates valid token, 0 indicates pad. Shape: (B, L)
        
    Returns:
        torch.Tensor: Sentence embeddings. Shape: (B, D)
    """
    token_embeddings = model_output[0] # (Batch, Length, Dimension)
    
    # 1. Expand attention mask to match embedding dimension (B, L, D)
    # Ensure explicit casting to token_embeddings dtype to avoid mixed-precision implicit upcasting
    input_mask_expanded = attention_mask.unsqueeze(-1).expand(token_embeddings.size()).to(token_embeddings.dtype)
    
    # 2. Weighted sum of active token embeddings
    sum_embeddings = torch.sum(token_embeddings * input_mask_expanded, dim=1)
    
    # 3. Sum active tokens per sequence and clamp denominator to prevent zero division
    sum_mask = input_mask_expanded.sum(dim=1)
    clamped_sum_mask = torch.clamp(sum_mask, min=1e-9)
    
    # 4. Compute mean vector
    return sum_embeddings / clamped_sum_mask
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER perform direct unmasked averaging or unclamped division
def mean_pooling_hazardous(model_output, attention_mask):
    token_embeddings = model_output[0]
    # BUG 1: Pollutes representation with pad token embeddings (<pad> token ID 1 is not zeroed)
    return token_embeddings.mean(dim=1)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T08:10:13.483Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797063013483",
    "title": "Zero-Division and Mask Clamping Invariant in Sequence Pooling",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-sentence-transformers-paraphrase-multilingual-mpnet-base-v2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea03aeb1140533ba325abadc04f0dd07fb7a546c7862cad5142fc3a907d90bda"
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
        "Harvested/verified timestamp recorded: 2026-12-12T08:10:13.484Z"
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
  "auth_token": "b5973ec4efc37565d302fac352b6169c2f3b73eeb79f16b76b4bea64bb84e488"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
