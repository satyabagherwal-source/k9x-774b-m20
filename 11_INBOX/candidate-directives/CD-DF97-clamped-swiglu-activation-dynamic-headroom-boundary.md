# Candidate Directive: [CD-DF97] Clamped SwiGLU Activation Dynamic Headroom Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T11:28:50.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T11:28:50.901Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing gated activation units (SwiGLU, GeGLU) in low-precision floating point pipelines (FP8/FP4/BF16), implementations MUST clamp the pre-activated gating signal to a strict mathematical upper bound (`swiglu_limit <= 10.0`) prior to multiplication.

**WHY**:
In SwiGLU, $\text{SwiGLU}(x) = (x W_{\text{gate}} \cdot \text{sigmoid}(\beta \cdot x W_{\text{gate}})) \odot (x W_{\text{up}})$. At large sequence lengths (1M context), outlier tokens accumulate gradient variance in deep MoE layers. Unbounded SwiGLU activations produce intermediate values exceeding the dynamic range of FP8 (`E4M3` max ~448, `E5M2` max ~57344) and FP4 (`E2M1` max ~6), resulting in catastrophic overflow to $\pm\infty$ or NaN propagation. Clamping at $10.0$ restricts maximum exponential growth to $10.0 \times 1.0 = 10.0$, preserving numerical stability while retaining 99.999% of non-linear expressiveness.

**WHEN TO APPLY**:
Apply to all SwiGLU/GeGLU implementations across deep LLM layers, especially when target runtimes execute mixed-precision FP8/FP4 quantization or sequences exceed 32,768 tokens.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class ClampedSwiGLU(nn.Module):
    """
    Production-grade SwiGLU layer implementing the DeepSeek-V4.1 swiglu_limit=10.0 contract.
    Guarantees strict floating-point range invariance under FP8/FP4 quantization.
    """
    def __init__(self, hidden_size: int, intermediate_size: int, swiglu_limit: float = 10.0):
        super().__init__()
        self.swiglu_limit = float(swiglu_limit)
        self.gate_proj = nn.Linear(hidden_size, intermediate_size, bias=False)
        self.up_proj = nn.Linear(hidden_size, intermediate_size, bias=False)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Step 1: Compute linear projections
        gate = self.gate_proj(x)
        up = self.up_proj(x)
        
        # Step 2: Invariant Check & Clamp
        # Clamping prevents exponential explosion during SiLU calculation:
        # silu(g) = g * sigmoid(g). If g > 10.0, clamp to 10.0.
        if self.swiglu_limit > 0.0:
            gate = torch.clamp(gate, min=-self.swiglu_limit, max=self.swiglu_limit)
            up = torch.clamp(up, min=-self.swiglu_limit, max=self.swiglu_limit)
            
        # Step 3: Gated Activation
        return F.silu(gate) * up
```

**NEGATIVE CONSTRAINT**:
```python
# DO NOT WRITE: Unbounded SwiGLU under FP8/FP4 quantization
def bad_swiglu(x, w_gate, w_up):
    # INVARIANT VIOLATION: If tokens produce w_gate dot products > 88.7 (float32 limit)
    # or > 12.0 in FP8/FP4 micro-tiling, gate * sigmoid(gate) overflows intermediate FP4 registers.
    # Result: Silent NaN injection into MoE routed paths.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T11:28:51.051Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796556531050",
    "title": "Clamped SwiGLU Activation Dynamic Headroom Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "35c809fbfec1e325baee7b92750c1a449a28a0fdd4692b3508794d3de5938342"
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
        "Harvested/verified timestamp recorded: 2026-12-06T11:28:51.051Z"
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
  "auth_token": "c3b665c9d8541f0c217df2a4abb0d40c880bf8d34ce3034807ae0dec795496c0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
