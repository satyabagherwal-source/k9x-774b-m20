# Candidate Directive: [CD-T33I] Logit Softcapping and SwiGLU Dynamic Range Clamping

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigachat4-708b-a41b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T18:59:56.392Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigachat4-708b-a41b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T18:59:56.392Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigachat4-708b-a41b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
In FP8 and BF16 ultra-deep MoE architectures (>60 layers, >500B parameters), all pre-softmax intermediate activations in SwiGLU gates MUST be strictly bounded using a hard saturation limit ($\text{limit} \le 10.0$), and the final pre-softmax vocabulary projection logits MUST be softcapped via scaled hyperbolic tangent:
$$\text{logits}_{\text{capped}} = C \cdot \tanh\left(\frac{\text{logits}}{C}\right), \quad C \in [20.0, 50.0]$$
Low-precision (FP8/BF16) routing engines MUST NOT emit unbounded logits or unrestrained SwiGLU products into normalization layers.

**WHY**:
In deep MoE models, expert dispatch divergence and accumulator quantization noise in FP8 matrix multiplication compounds exponentially through 64 layers. Without SwiGLU clamping (`swiglu_limit: 10`), unbounded $\text{SiLU}(x) \cdot y$ produces activations $> 10^4$, driving LayerNorm/RMSNorm inverse square roots to underflow or creating extreme gradients that cause `NaN` token collapse. Similarly, without logit softcapping (`final_logit_softcapping: 30.0`), vocabulary projection dot products on 7168-dimensional embeddings hit extreme magnitudes ($\pm 200$), causing softmax to collapse into a one-hot deterministic distribution or produce `inf - inf = NaN` during loss computation.

**WHEN TO APPLY**:
Apply to all causal language models trained or served with FP8/BF16 precision using SwiGLU activations and vocabulary dimensions $> 64,000$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F


class ClampedSwiGLU(nn.Module):

    def __init__(
        self,
        hidden_dim: int,
        intermediate_dim: int,
        swiglu_limit: float = 10.0,
    ):
        super().__init__()
        self.w1 = nn.Linear(hidden_dim, intermediate_dim, bias=False)  # Gate
        self.w2 = nn.Linear(hidden_dim, intermediate_dim, bias=False)  # Up
        self.w3 = nn.Linear(intermediate_dim, hidden_dim, bias=False)  # Down
        self.swiglu_limit = swiglu_limit

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        gate = self.w1(x)
        up = self.w2(x)

        # Invariant: Clamp pre-activation gate to prevent dynamic range explosion in FP8
        if self.swiglu_limit is not None and self.swiglu_limit > 0.0:
            gate = torch.clamp(gate, min=-self.swiglu_limit, max=self.swiglu_limit)
            up = torch.clamp(up, min=-self.swiglu_limit, max=self.swiglu_limit)

        activated = F.silu(gate) * up
        return self.w3(activated)


def apply_logit_softcapping(
    logits: torch.Tensor, cap_value: float = 30.0
) -> torch.Tensor:
    """Softcaps raw unbounded logits into [-cap_value, +cap_value] using tanh."""

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T18:59:56.525Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796842796525",
    "title": "Logit Softcapping and SwiGLU Dynamic Range Clamping",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigachat4-708b-a41b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "60d28128a34cd298460a3dac6e93692f34519bcdd6567f73c2362e7cc6e168ca"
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
        "Harvested/verified timestamp recorded: 2026-12-09T18:59:56.525Z"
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
  "auth_token": "ba716ac568800ef8e09853cc50b22148091304710b1e180309288b4ef6333607"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
