# Candidate Directive: [CD-T0W6] Approximate Fast-Math Invariant (Quick-GELU Numerical Safety)

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-clip-vit-base-patch32-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T10:10:05.168Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-clip-vit-base-patch32-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T10:10:05.168Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-clip-vit-base-patch32-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning models compiled with custom non-linearities such as `Quick-GELU` ($x \cdot \sigma(1.702 \cdot x)$), the activation function MUST be explicitly verified for mathematical identity alignment across execution targets (PyTorch JIT, ONNX, TensorRT, CoreML), and intermediate products MUST be protected against half-precision (FP16) overflow saturation at values $|x| > 38.0$.

**WHY**:
Standard `GELU` utilizes $0.5x(1 + \text{erf}(x/\sqrt{2}))$. OpenAI CLIP replaces this with `Quick-GELU`: $x \cdot \text{sigmoid}(1.702x)$. In FP16 arithmetic, $1.702 \times x$ overflows FP16 dynamic range when $x > 38.5$, producing `inf` which results in `NaN` during backpropagation or non-deterministic classification failures during inference.

**WHEN TO APPLY**:
Deep learning compilers, ONNX exports, custom C++/CUDA kernels implementing OpenAI CLIP vision or text backbones.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class QuickGELU(nn.Module):
    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Cast constant to match tensor dtype to prevent implicit promotion
        # In FP16, clamp input to avoid intermediate overflow in 1.702 * x
        if x.dtype == torch.float16:
            x_clamped = torch.clamp(x, min=-38.0, max=38.0)
            return x_clamped * torch.sigmoid(1.702 * x_clamped)
        return x * torch.sigmoid(1.702 * x)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Swapping QuickGELU with Standard PyTorch GELU without checkpoint weight adaptation
class IncompatibleMLP(nn.Module):
    def __init__(self, dim):
        super().__init__()
        self.fc1 = nn.Linear(dim, dim * 4)
        # CRITICAL ERROR: Replacing QuickGELU with nn.GELU() alters activation topography,
        # degrading zero-shot top-1 accuracy by >3.5% across ImageNet-1k benchmarks.
        self.act = nn.GELU() 
        self.fc2 = nn.Linear(dim * 4, dim)
```

**VERIFICATION METHOD**:
Validate divergence thresholds between QuickGELU and standard GELU:
```python
def test_quick_gelu_divergence():
    x = torch.linspace(-3, 3, 100)
    quick = QuickGELU()(x)
    standard = torch.nn.functional.gelu(x)
    max_diff = torch.max(torch.abs(quick - standard)).item()
    # Ensure developer does not inadvertently substitute exact GELU where QuickGELU is mathematically expected
    assert max_diff > 0.01, "Error: Activation does not conform to QuickGELU profile"
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T10:10:05.381Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798366205381",
    "title": "Approximate Fast-Math Invariant (Quick-GELU Numerical Safety)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-clip-vit-base-patch32-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7e1e1ecbf987666e7ae5697a013236cb00d3b4b634e6bdd3711829bb9c40ca4a"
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
        "Harvested/verified timestamp recorded: 2026-12-27T10:10:05.381Z"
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
  "auth_token": "4c26cd5598e30b08a317923941968f0661fb9676c5498d19d1fff07161080a8e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
