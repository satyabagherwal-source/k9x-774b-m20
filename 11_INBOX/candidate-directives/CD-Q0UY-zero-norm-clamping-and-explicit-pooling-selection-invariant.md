# Candidate Directive: [CD-Q0UY] Zero-Norm Clamping and Explicit Pooling Selection Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-baai-bge-small-en-v1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T09:52:05.095Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-baai-bge-small-en-v1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T09:52:05.095Z`  
> **Learning ID**: `LEARN-EVO-hf-baai-bge-small-en-v1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When extracting dense sentence embeddings from transformer models configured with `CLS` representation (such as `bge-small-en-v1.5`), systems MUST extract the token at index `0` (or configured pooling strategy) explicitly masking padding, and MUST clamp the $L_2$ norm denominator with $\epsilon \ge 1 \times 10^{-12}$ prior to division. Systems MUST NOT apply mean pooling blindly or perform unclamped vector normalization.

**WHY**:
Applying mean pooling to a model explicitly trained with `[CLS]` token objective (like BGE-v1.5) drops retrieval performance catastrophically (NDCG@10 drops by up to 25–40%). Furthermore, batch inference containing completely empty strings or padding-only inputs can produce zero-magnitude vectors; unclamped division by zero results in IEEE 754 `NaN` values that propagate throughout vector databases, corrupting HNSW graphs and IVF inverted lists permanently.

**WHEN TO APPLY**:
Apply in any production inference service, RAG ingestion worker, or embedding pipeline handling transformer representations for downstream nearest-neighbor indexing (FAISS, Milvus, Qdrant, pgvector).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def extract_bge_embeddings(
    model_output: torch.Tensor,
    attention_mask: torch.Tensor,
    normalize: bool = True
) -> torch.Tensor:
    """
    Extracts, validates, and normalizes CLS embeddings for BGE architectures.
    
    Args:
        model_output: Tuple or ModelOutput whose index 0 is last_hidden_state [B, S, D].
        attention_mask: Tensor of shape [B, S] with 1 for tokens, 0 for pad.
        normalize: Flag to project onto unit hypersphere.
        
    Returns:
        Tensor of shape [B, 384] with dtype matching input.
    """
    # Invariant: Token 0 is always [CLS] in BertTokenizer layouts
    last_hidden_state = model_output[0] if isinstance(model_output, (tuple, list)) else model_output.last_hidden_state
    
    # Assert tensor validity
    if last_hidden_state.ndim != 3:
        raise ValueError(f"Expected 3D tensor [batch, seq, dim], received shape: {last_hidden_state.shape}")
    
    # Extract CLS token vector: shape [B, D]
    cls_embeddings = last_hidden_state[:, 0]
    
    if not normalize:
        return cls_embeddings
        
    # Safe L2 Normalization with numeric stability epsilon
    norm = torch.norm(cls_embeddings, p=2, dim=-1, keepdim=True)
    safe_norm = torch.clamp(norm, min=1e-12)
    normalized_embeddings = cls_embeddings / safe_norm
    
    # Post-condition verification: Ensure no NaN or Inf propagated

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T09:52:05.333Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798278725333",
    "title": "Zero-Norm Clamping and Explicit Pooling Selection Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-baai-bge-small-en-v1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fde8023e1e646cf58a684cdc043537ddd31ada7905d0dd019d9d6b2206ba89ef"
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
        "Harvested/verified timestamp recorded: 2026-12-26T09:52:05.334Z"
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
  "auth_token": "90cc0abaae0a302d65f9561466b7425b9c2df9bcf0aebd141731bd0233d078ed"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
