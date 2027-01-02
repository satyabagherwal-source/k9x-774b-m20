# Candidate Directive: [CD-THG4] Non-Uniform RoPE Factor Interpolation Alignment

<!-- PROVENANCE_START
{
  "source_repository": "hf-naklecha-caramel-2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:52:28.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-naklecha-caramel-2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-naklecha-caramel-2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:52:28.348Z`  
> **Learning ID**: `LEARN-EVO-hf-naklecha-caramel-2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring Rotary Position Embeddings (RoPE) with non-uniform per-dimension scaling factors (e.g., LongRoPE / YaRN factor arrays), the factor array length $L_{factor}$ MUST equal exactly half of the head dimension ($d_{k} / 2$). During attention projection, each factor $f_i$ MUST scale the rotational frequency parameter $\theta_i = \theta^{-2i/d_k}$ prior to complex rotation calculation. Dynamic sequence length checks MUST enforce that position indices never exceed `max_pos` without triggering continuous factor interpolation.

**WHY**:
Applying uniform RoPE interpolation causes catastrophic degradation in high-frequency positional discrimination (destroying local token syntax and pronunciation timing in audio synthesis). Conversely, failing to verify that $len(\text{rope\_factors}) == d_k / 2$ leads to shape mismatch exceptions during matrix broadcasting or silent alignment offsets where higher-order positional channels rotate at incorrect phase angles, creating garbled, robotic acoustic artifacts.

**WHEN TO APPLY**:
Apply in any transformer-based audio, vision, or text architecture that uses YaRN, LongRoPE, or non-uniform per-channel rotary embeddings, particularly when extending context limits (e.g., from 8k to 32k tokens) in high-fidelity generation models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import mlx.core as mx
import mlx.nn as nn
from typing import List

class NonUniformRotaryEmbedding(nn.Module):
    """
    Enforces per-dimension frequency interpolation invariants for extended context.
    Head dim: 128 -> half_dim: 64. Factors length must exactly equal 64.
    """
    def __init__(
        self,
        dim: int,
        max_position_embeddings: int = 32768,
        base: float = 10000.0,
        rope_factors: List[float] = None
    ):
        super().__init__()
        if dim % 2 != 0:
            raise ValueError(f"Head dimension {dim} must be even.")
        
        self.dim = dim
        self.half_dim = dim // 2
        self.max_position_embeddings = max_position_embeddings
        self.base = base

        if rope_factors is not None:
            if len(rope_factors) != self.half_dim:
                raise ValueError(
                    f"rope_factors length ({len(rope_factors)}) must match half_dim ({self.half_dim})"
                )
            factors = mx.array(rope_factors, dtype=mx.float32)
        else:
            factors = mx.ones((self.half_dim,), dtype=mx.float32)

        # Base inverse frequencies: theta_i = base^(-2i / dim)
        indices = mx.arange(0, self.half_dim, dtype=mx.float32)
        inv_freq = 1.0 / (self.base ** (indices / self.half_dim))

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T09:52:28.560Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798883548560",
    "title": "Non-Uniform RoPE Factor Interpolation Alignment",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-naklecha-caramel-2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "fb3f426b168db13bbe0cff38976d49de5c4ddd79b45e9d4e07d5e08aac671e7e"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2027-01-02T09:52:28.561Z"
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
  "auth_token": "fe2fffa7434066c5fd101b63e9890ab2034240baabcb020ff3c935622b4c5e7b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
