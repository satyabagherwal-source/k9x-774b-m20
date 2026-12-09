# Candidate Directive: [CD-N57J] Unit-Offset RMSNorm Mathematical Precision Preservation

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-medgemma-2-e4b-it-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:35:26.807Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-medgemma-2-e4b-it-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:35:26.807Z`  
> **Learning ID**: `LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Custom inference pipelines, quantization wrappers (AWQ/GPTQ/FP8), and C++/CUDA kernels for Gemma-2 based systems MUST implement RMSNorm using the unit-offset invariant: $\text{RMSNorm}(x) = \frac{x}{\sqrt{\frac{1}{d} \sum_{i=1}^d x_i^2 + \epsilon}} \times (1 + \gamma)$. Implementations MUST NOT substitute standard LLaMA-style RMSNorm ($x \times \gamma / \text{RMS}(x)$) where $\gamma$ is initialized to 1.0.

**WHY**:
Gemma-2 weights for normalization layers are trained with zero-mean/residual initialization where parameter tensor `weight` represents $\gamma$, and the actual scaling multiplier is $(1 + \gamma)$. Loading these weights into a standard RMSNorm kernel designed for LLaMA yields an effective scaling factor of $\gamma$ (values close to 0 instead of ~1.0), collapsing the forward activations to near zero and completely destroying model inference output.

**WHEN TO APPLY**:
All tensor quantization, model serialization/deserialization, CUDA kernel bindings, and ONNX graph exports of Gemma-2/MedGemma models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class Gemma2RMSNorm(nn.Module):
    def __init__(self, dim: int, eps: float = 1e-6):
        super().__init__()
        self.eps = eps
        # Parameter is initialized to zeros in Gemma architectures
        self.weight = nn.Parameter(torch.zeros(dim))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Calculate variance across hidden dimension in fp32 for numerical stability
        variance = x.to(torch.float32).pow(2).mean(dim=-1, keepdim=True)
        norm_x = x * torch.rsqrt(variance + self.eps)
        # Invariant: unit-offset scaling (1.0 + weight)
        return norm_x * (1.0 + self.weight.to(x.dtype))
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Standard LLaMA-style RMSNorm applied to Gemma weights
class LlamaRMSNorm(nn.Module):
    def __init__(self, dim: int, eps: float = 1e-6):
        super().__init__()
        self.eps = eps
        self.weight = nn.Parameter(torch.ones(dim))

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        variance = x.to(torch.float32).pow(2).mean(-1, keepdim=True)
        # CRITICAL BUG: When Gemma weights (initialized near 0) are loaded into weight,
        # (x * rsqrt) is multiplied by ~0.0 instead of (1.0 + 0.0), zeroing hidden states!
        return x * torch.rsqrt(variance + self.eps) * self.weight
```

**VERIFICATION METHOD**:
```python
def test_gemma_unit_offset_rmsnorm():
    dim = 2560

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:35:27.006Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796808927006",
    "title": "Unit-Offset RMSNorm Mathematical Precision Preservation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-medgemma-2-e4b-it-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "937e7d86e5f93755f039a6bde4c6ccb3cd06d7c5b5737683c9cb6e8dba177a29"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:35:27.006Z"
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
  "auth_token": "118ea50cd41bfe84fed2b649381c2e8f3d4fa2ed9775bffcdb9ee9cb81f73580"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
