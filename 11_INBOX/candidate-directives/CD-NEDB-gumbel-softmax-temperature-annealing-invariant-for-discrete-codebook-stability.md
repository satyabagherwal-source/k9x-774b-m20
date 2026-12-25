# Candidate Directive: [CD-NEDB] Gumbel-Softmax Temperature Annealing Invariant for Discrete Codebook Stability

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-25T08:38:23.379Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-25T08:38:23.379Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing Gumbel-Softmax relaxation to optimize discrete quantization grids and coordinate assignments, the optimization loop MUST clamp the temperature parameter $\tau$ using an explicit lower bound $\tau_{min} \ge 0.15$ and MUST re-normalize straight-through estimator (STE) gradients by the spectral norm of the weight block. Softmax sampling MUST NOT be evaluated in standard single-precision without logarithmic stabilization (`log_softmax` over unnormalized logits).

**WHY**:
As temperature $\tau \to 0$, the Gumbel-Softmax distribution approximates a one-hot vector, but the gradient of the continuous relaxation $\frac{\partial \hat{W}}{\partial z}$ diverges to infinity ($\mathcal{O}(1/\tau)$), causing catastrophic gradient explosions in FP16/BF16 latent weights during the backward pass of ultra-low bit quantization. This destroys the convergence of router tensors and induces NaN propagation across downstream transformer layers.

**WHEN TO APPLY**:
Any gradient-based post-training quantization pipeline (GSQ, BitNet, Differentiable Quantization) targeting sub-2-bit representations.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class GSQDiscreteQuantizer(nn.Module):
    def __init__(self, codebook_values: torch.Tensor, tau_init: float = 1.0, tau_min: float = 0.18):
        super().__init__()
        # Ensure codebook is registered as an immutable 1D tensor buffer
        self.register_buffer("codebook", codebook_values.view(1, -1)) # Shape: [1, K]
        self.tau = tau_init
        self.tau_min = tau_min

    def forward(self, x: torch.Tensor, step: int, max_steps: int) -> torch.Tensor:
        """
        x: Input weight tensor to quantize [B, G]
        step: Current optimization step
        max_steps: Maximum training steps
        """
        # Cosine annealing schedule with hard floor
        progress = float(step) / float(max(1, max_steps))
        current_tau = max(self.tau_min, self.tau * (0.5 * (1.0 + torch.cos(torch.tensor(progress * 3.14159265359)))))
        
        # Compute L2 distances to codebook centroids: -0.5 * (x - c)^2
        # x: [B, G, 1], codebook: [1, 1, K]
        x_expanded = x.unsqueeze(-1)
        distances = -0.5 * torch.pow(x_expanded - self.codebook, 2)
        
        # Log-domain stabilization to prevent numerical underflow
        logits = distances / current_tau
        
        if self.training:
            # Gumbel perturbation for stochastic exploration
            gumbel_noise = -torch.empty_like(logits).exponential_().log()
            soft_assignments = F.softmax(logits + gumbel_noise, dim=-1)
            
            # Straight-Through Estimator (STE) discretization
            hard_idx = torch.argmax(soft_assignments, dim=-1)
            hard_assigned = self.codebook.squeeze(0)[hard_idx]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T08:38:23.615Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798187903615",
    "title": "Gumbel-Softmax Temperature Annealing Invariant for Discrete Codebook Stability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-deepseek-v4.1-flash-1214-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "13c7200d70589051b6bd0b1ca2d01343279c6dc0492ad229a7036c69e320c717"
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
        "Harvested/verified timestamp recorded: 2026-12-25T08:38:23.615Z"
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
  "auth_token": "e5934eb90e76b7245771829dd6ef6cb9f8d3b2276eb02f4fefc84ca724562539"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
