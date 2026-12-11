# Candidate Directive: [CD-QSZA] Pre-Normalization Prefix Slicing Invariant for Matryoshka Embeddings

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
When serving or indexing Matryoshka Representation Learning (MRL) embeddings, any dimensionality truncation MUST occur on the raw unnormalized logits prior to applying L2 vector normalization. Slicing an already L2-normalized vector without re-normalizing MUST NEVER occur.

**WHY**:
Dense retrieval metrics (cosine similarity, inner product) rely on the vector residing strictly on the unit hypersphere ($S^{d-1}$, where $\sum_{i=1}^d v_i^2 = 1.0$). If an agent slices an already normalized 768-dimensional vector $V$ down to 128 dimensions ($V_{1:128}$), the truncated vector norm drops to $\|V_{1:128}\|_2 = \sqrt{\sum_{i=1}^{128} v_i^2} < 1.0$. If this truncated sub-vector is ingested directly into maximum inner product search (MIPS) indexes (e.g., FAISS, HNSWLib, Qdrant) that bypass cosine normalization for performance, cross-item similarity scores degrade catastrophically, collapsing rank order precision by up to 40%.

**WHEN TO APPLY**:
Applies to all vector generation pipelines, RAG ingestion services, embedding caching layers, and search indexers utilizing models with nested representation capabilities (e.g., EmbeddingGemma, Nomic-Embed, OpenAI text-embedding-3).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

def extract_mrl_embedding(
    raw_hidden_states: np.ndarray, 
    target_dim: int = 256, 
    eps: float = 1e-12
) -> np.ndarray:
    """
    Extracts, truncates, and normalizes an MRL representation.
    
    Invariant 1: target_dim must be within supported MRL nested sets.
    Invariant 2: Truncation MUST precede normalization.
    Invariant 3: Division by zero avoided via clamped epsilon.
    """
    allowed_dims = {128, 256, 512, 768}
    if target_dim not in allowed_dims:
        raise ValueError(f"Invalid MRL target dimension {target_dim}. Allowed: {allowed_dims}")
    
    # Ensure float32 precision for geometric stability during norm computation
    if raw_hidden_states.dtype != np.float32:
        raw_hidden_states = raw_hidden_states.astype(np.float32)

    # Truncate BEFORE normalization
    truncated = raw_hidden_states[..., :target_dim]
    
    # Compute L2 norm along the feature dimension
    norm = np.linalg.norm(truncated, ord=2, axis=-1, keepdims=True)
    norm = np.maximum(norm, eps)
    
    # Project to unit hypersphere
    normalized = truncated / norm
    return normalized
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Normalizing the full vector first, then slicing without re-normalizing.
def bad_mrl_embedding(raw_hidden_states: np.ndarray, target_dim: int = 256) -> np.ndarray:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:13:38.611Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796980418611",
    "title": "Pre-Normalization Prefix Slicing Invariant for Matryoshka Embeddings",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-embeddinggemma-2-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "113b563587139d1dcf2f5f7a05573058554e20f293abcfe7dc56f16a1c410604"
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:13:38.612Z"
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
  "auth_token": "a351fcc99abe1f81e300f415e47e6e1ca746de46a4665a1e5841c47e3bd4dad3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
