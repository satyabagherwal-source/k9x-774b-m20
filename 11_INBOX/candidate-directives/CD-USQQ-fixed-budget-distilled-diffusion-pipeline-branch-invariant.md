# Candidate Directive: [CD-USQQ] Fixed-Budget Distilled Diffusion Pipeline Branch Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-bytedance-dreamlite2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T01:29:36.549Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-bytedance-dreamlite2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-bytedance-dreamlite2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T01:29:36.549Z`  
> **Learning ID**: `LEARN-EVO-hf-bytedance-dreamlite2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing or executing a distilled, low-step diffusion pipeline designed for single-pass evaluation (e.g., `DreamLite2MobilePipeline` or step-distilled DiTs), the engine **MUST NOT** allocate or construct classifier-free guidance batch splits ($2\times$ or $3\times$ batch tensor expansions), and **MUST** strictly assert `guidance_scale == 1.0` (or `guidance_scale <= 1.0 + \epsilon`) and `num_inference_steps == N_distilled` (e.g., 4) before executing latent tensor allocation.

**WHY**:
Running CFG concatenation on a model distilled to operate without guidance scales doubles or triples GPU VRAM allocations for intermediate activations ($[B \cdot K, C, H, W]$ where $K \in \{2, 3\}$), triggers OOM failures on constrained mobile/edge unified memory architectures, and mathematically degrades the distilled trajectory by applying linear extrapolation over latents that already encode guidance vector fields.

**WHEN TO APPLY**:
Apply to all edge, mobile, and real-time diffusion pipelines where models are distilled via score distillation sampling (SDS), progressive distillation, or consistency trajectory mapping.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Optional, List, Union
import torch

class DreamLite2MobileExecutionGuard:
    SUPPORTED_STEPS: int = 4
    
    @classmethod
    def validate_and_configure_latents(
        cls,
        batch_size: int,
        num_channels_latents: int,
        height: int,
        width: int,
        num_inference_steps: int,
        guidance_scale: float,
        device: torch.device,
        dtype: torch.dtype,
    ) -> torch.Tensor:
        # Invariant 1: Enforce exact step budget for distilled trajectory
        if num_inference_steps != cls.SUPPORTED_STEPS:
            raise ValueError(
                f"Distilled pipeline contract violation: num_inference_steps must be exactly "
                f"{cls.SUPPORTED_STEPS}, got {num_inference_steps}."
            )
        
        # Invariant 2: Guidance scale must not trigger multi-branch evaluation
        if abs(guidance_scale - 1.0) > 1e-5:
            raise ValueError(
                f"Distilled pipeline contract violation: guidance_scale must be 1.0 (CFG disabled). "
                f"Supplied guidance_scale={guidance_scale} introduces invalid batch expansion."
            )
            
        # Allocate single-branch latents without K-factor batch inflation
        latents = torch.randn(
            (batch_size, num_channels_latents, height, width),
            device=device,
            dtype=dtype,
        )

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T01:29:36.767Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798853376766",
    "title": "Fixed-Budget Distilled Diffusion Pipeline Branch Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-bytedance-dreamlite2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e837604f517fe663b85f3e985b88629d44601db5cc5882ea01421be2cb4ca179"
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
        "Harvested/verified timestamp recorded: 2027-01-02T01:29:36.767Z"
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
  "auth_token": "de01e707c41a349e566f7fcdd582e3527b1be6d7d1788527a7ac2522a6ac09fd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
