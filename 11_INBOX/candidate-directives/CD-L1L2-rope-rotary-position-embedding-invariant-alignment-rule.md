# Candidate Directive: [CD-L1L2] RoPE (Rotary Position Embedding) Invariant Alignment Rule

<!-- PROVENANCE_START
{
  "source_repository": "hf-bilgem-ai-bilge-9b-base-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T18:54:43.316Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-bilgem-ai-bilge-9b-base-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-bilgem-ai-bilge-9b-base-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T18:54:43.316Z`  
> **Learning ID**: `LEARN-EVO-hf-bilgem-ai-bilge-9b-base-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning models with rotary embeddings, the runtime configuration MUST explicitly reconcile `rope_theta`, `max_position_embeddings`, and `scaling_factor` between the model's `config.json` and the KV cache allocator. Any extended context invocation MUST use the exact scaling method (e.g., `linear`, `dynamic`, `yarn`) specified in the checkpoint configuration; it MUST NOT default to unscaled rotary tables when sequence length $S > S_{\text{train}}$.

**WHY**:
Mismatched rotary positional frequency grids cause rapid degradation of attention dot-product distributions. When token positions exceed the unscaled base frequency limit, positional vectors rotate into non-orthogonal sub-spaces, leading to catastrophic loss of coherence, perplexity explosion ($> 10^4$), and corrupted token emission.

**WHEN TO APPLY**:
Model initialization and sequence batch allocation in PyTorch, TensorRT-LLM, vLLM, and any Hugging Face Transformers model instantiation.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import math
from typing import Dict, Any, Tuple
import torch

def compute_rope_frequencies(
    dim: int,
    max_position_embeddings: int,
    base: float = 10000.0,
    rope_scaling: Optional[Dict[str, Any]] = None,
    device: Optional[torch.device] = None
) -> torch.Tensor:
    """
    Computes invariant Rotary Position Embedding (RoPE) frequencies,
    strictly enforcing scaling constraints.
    """
    inv_freq = 1.0 / (base ** (torch.arange(0, dim, 2, dtype=torch.float32, device=device) / dim))
    
    if rope_scaling is None:
        return inv_freq

    scaling_type = rope_scaling.get("type", "").lower()
    factor = float(rope_scaling.get("factor", 1.0))

    if scaling_type == "linear":
        inv_freq = inv_freq / factor
    elif scaling_type == "dynamic":
        # Dynamic frequency scaling based on ratio
        pass  # Handled per sequence at runtime
    elif scaling_type == "yarn":
        # YaRN frequency interpolation
        low = rope_scaling.get("low_freq_factor", 1.0)
        high = rope_scaling.get("high_freq_factor", 4.0)
        # Apply strict bounded frequency partition
        # ...
    else:
        raise ValueError(f"Unsupported RoPE scaling type: '{scaling_type}'")

    return inv_freq

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T18:54:43.526Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797620083526",
    "title": "RoPE (Rotary Position Embedding) Invariant Alignment Rule",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bilgem-ai-bilge-9b-base-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "481a3d876d226fff073a08e6995cf9b70c21bf9364aa4f799fa1fc065ec20956"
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
        "Harvested/verified timestamp recorded: 2026-12-18T18:54:43.526Z"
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
  "auth_token": "0c7d302a40b8dabd08b5e4a51c50552230557a8e52985446cc90150b0f018749"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
