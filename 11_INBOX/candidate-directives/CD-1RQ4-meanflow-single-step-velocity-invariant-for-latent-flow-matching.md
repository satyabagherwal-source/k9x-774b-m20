# Candidate Directive: [CD-1RQ4] MeanFlow Single-Step Velocity Invariant for Latent Flow Matching

<!-- PROVENANCE_START
{
  "source_repository": "hf-higurashi-ai-haru-4b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T08:08:12.488Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-higurashi-ai-haru-4b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-higurashi-ai-haru-4b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T08:08:12.488Z`  
> **Learning ID**: `LEARN-EVO-hf-higurashi-ai-haru-4b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In real-time continuous latent generation heads using Flow Matching or MeanFlow formulations, the velocity vector field prediction MUST be evaluated with explicit deterministic time-interval embeddings and bounded within a single Euler integration step ($N_{\text{steps}} = 1$) under fixed non-zero classifier-free guidance scales during online inference.
**WHY**:
Iterative diffusion models (e.g., 20–50 steps) cannot satisfy sub-100ms real-time conversational budgets. Multi-step sampling introduces non-deterministic thread contention and GPU pipeline stalls. Bounding generation to a calibrated single-step MeanFlow vector field eliminates sampling latency while avoiding the codebook collapse and discrete codebook allocation bugs inherent in multi-codebook RVQ heads.
**WHEN TO APPLY**:
Real-time continuous token/latent generation, ultra-low-latency voice synthesis, single-pass diffusion-based controller heads.
**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MeanFlowSingleStepHead(nn.Module):
    """
    Deterministic 1-step velocity integration head for continuous latents.
    z_1 = z_0 + v_theta(z_0, h, t_interval) * dt
    """
    def __init__(
        self, 
        hidden_size: int = 2560, 
        latent_dim: int = 64, 
        num_layers: int = 4, 
        ffn_ratio: float = 3.0,
        interval_embed: float = 7.0,
        guidance_scale: float = 1.5
    ):
        super().__init__()
        self.hidden_size = hidden_size
        self.latent_dim = latent_dim
        self.interval_embed_val = interval_embed
        self.guidance_scale = guidance_scale
        
        intermediate_dim = int(hidden_size * ffn_ratio)
        layers = []
        in_dim = hidden_size + latent_dim + 1 # [LM hidden state, noise latent, time interval]
        for i in range(num_layers):
            out_dim = intermediate_dim if i < num_layers - 1 else latent_dim
            layers.append(nn.Linear(in_dim, out_dim))
            if i < num_layers - 1:
                layers.append(nn.SiLU())
                in_dim = intermediate_dim
        self.net = nn.Sequential(*layers)

    def forward(self, h_t: torch.Tensor) -> torch.Tensor:
        """
        Executes exactly 1 deterministic step from prior noise to continuous latent.
        """
        batch_size = h_t.size(0)
        # Sample base standard normal prior: z_0 ~ N(0, I)
        z_0 = torch.randn(batch_size, self.latent_dim, device=h_t.device, dtype=h_t.dtype)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T08:08:12.699Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797494892699",
    "title": "MeanFlow Single-Step Velocity Invariant for Latent Flow Matching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-higurashi-ai-haru-4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "5ee8e0c6ef57682314a9e82ed39deed347ed668f7fd27954291bf607fe0c70de"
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
        "Harvested/verified timestamp recorded: 2026-12-17T08:08:12.699Z"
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
  "auth_token": "4f05256c15a2f36d15f82da12f3cfff0952e75e66f94d9cb1379b158cab083f3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
