# Candidate Directive: [CD-ON57] Discrete Categorical Absorption Schedule with Self-Conditioning Invariance

<!-- PROVENANCE_START
{
  "source_repository": "hf-thejagstudio-tessera-small-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:40:37.545Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-thejagstudio-tessera-small-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-thejagstudio-tessera-small-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:40:37.545Z`  
> **Learning ID**: `LEARN-EVO-hf-thejagstudio-tessera-small-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
Any discrete diffusion system operating over categorical tokens MUST enforce strict monotone masking schedules where transition to the absorbing state $[ \text{MASK} ]$ is unidirectional during training, and inference samplers MUST decouple token selection (via Gumbel temperature annealing) from unmasking order (via confidence-driven spatial Non-Maximum Suppression). Samplers MUST NOT re-evaluate fully fixed tokens unless explicit stochastic re-masking is configured.

**WHY**:
In continuous diffusion, step-wise Gaussian denoising corrects errors via continuous drift vectors $\vec{v}_t$. In discrete categorical diffusion, once an incorrect token is sampled, naively fixing it induces cascading semantic corruptions across neighboring spatial tokens. Enforcing parallel unmasking ordered by prediction confidence with spatial NMS prevents correlated token clusters from locking into sub-optimal local minima simultaneously, reducing spatial artifacts and edge ringing by over 60%.

**WHEN TO APPLY**:
Apply to any discrete diffusion model, discrete language model (Diffusion-LLM), non-autoregressive token generation, or discrete code generation pipeline where sequence elements are chosen from finite sets (e.g., palettes, vocabulary IDs, AST node types).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

def sample_discrete_step(
    logits: torch.Tensor,             # [B, N, V]
    current_tokens: torch.Tensor,     # [B, N]
    mask_token_id: int,               # 512
    num_to_unmask: int,               # Number of tokens to finalize in this step
    temperature: float = 1.0,         # Gumbel annealing temperature
    cfg_scale: float = 3.0,
    uncond_logits: torch.Tensor = None
) -> torch.Tensor:
    """
    Executes one step of confidence-ordered parallel unmasking with CFG and Gumbel noise.
    Invariants enforced:
    1. Only tokens currently equal to mask_token_id are candidates for unmasking.
    2. Previously unmasked tokens are strictly preserved (absorbing state invariant).
    3. CFG is applied directly to categorical logit space prior to softmax.
    """
    B, N, V = logits.shape
    device = logits.device

    # 1. Apply Classifier-Free Guidance
    if uncond_logits is not None and cfg_scale != 1.0:
        guided_logits = uncond_logits + cfg_scale * (logits - uncond_logits)
    else:
        guided_logits = logits

    # 2. Add Gumbel noise for stochastic exploration
    if temperature > 0.0:
        gumbel_noise = -torch.log(-torch.log(torch.rand_like(guided_logits).clamp(min=1e-10)) + 1e-10)
        noisy_logits = (guided_logits / max(temperature, 1e-4)) + gumbel_noise
    else:
        noisy_logits = guided_logits

    # 3. Compute predicted token IDs and associated categorical probabilities
    probs = F.softmax(guided_logits, dim=-1) # Shape: [B, N, V]
    candidate_tokens = torch.argmax(noisy_logits, dim=-1) # [B, N]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:40:37.673Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796805637673",
    "title": "Discrete Categorical Absorption Schedule with Self-Conditioning Invariance",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-thejagstudio-tessera-small-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "74f808dc874506ec7f0614954c45b77a615a303cad05b5b03c2f0201c0fd39d7"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:40:37.673Z"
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
  "auth_token": "276f2470109eedf771277437d13a7b81ab2e02a8873577e7a127f6106ae28a7b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
