# Candidate Directive: [CD-MBYS] Embedded Trajectory Schedule Immutability

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen-image-2.1-turbo-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T05:03:51.928Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen-image-2.1-turbo-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T05:03:51.928Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen-image-2.1-turbo-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving few-step distilled generative models ($\le 12$ steps), the generation pipeline MUST read noise schedules (`sigmas` or `timesteps`) directly from immutable checkpoint config artifacts and MUST NOT construct dynamic parametric schedules from client-specified `num_inference_steps` without explicit checkpoint profile validation.

**WHY**:
In distilled flow-matching trajectories (rectified flow, progressive distillation, shortcut models), timesteps do not follow smooth geometric or cosine curves. Discretization points are non-linear empirical minima optimized during student training. Allowing client-side schedulers to recalculate $dt$ across default step linspaces causes immediate divergence to high-frequency color blotches or total structural collapse.

**WHEN TO APPLY**:
Any text-to-image, text-to-audio, or generative diffusion pipeline operating at 1 to 12 steps (e.g., Turbo, Lightning, Flash, Hyper distillation).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Optional
import torch
from diffusers.schedulers import FlowMatchEulerDiscreteScheduler

class PipelineSigmaRegistry:
    """
    Enforces exact pipeline-configured sigma consumption.
    Prevents client scheduler overrides from recalculating linspace schedules.
    """
    def __init__(self, default_sigmas: list[float]):
        if not default_sigmas or len(default_sigmas) < 2:
            raise ValueError("Pipeline configuration must contain a valid sigma trajectory.")
        self._preset_sigmas = torch.tensor(default_sigmas, dtype=torch.float32)

    def resolve_sigmas(
        self, 
        scheduler: FlowMatchEulerDiscreteScheduler, 
        requested_steps: Optional[int] = None
    ) -> torch.Tensor:
        # Check if scheduler holds hardcoded sigmas from model checkpoint
        if hasattr(scheduler.config, "sigmas") and scheduler.config.sigmas is not None:
            sigmas = torch.tensor(scheduler.config.sigmas, dtype=torch.float32)
            if requested_steps is not None and requested_steps != (len(sigmas) - 1):
                raise ValueError(
                    f"Distilled model mismatch: Checkpoint mandates {len(sigmas) - 1} steps "
                    f"based on embedded sigmas, but caller requested {requested_steps} steps."
                )
            return sigmas
            
        if requested_steps is None or requested_steps == (len(self._preset_sigmas) - 1):
            return self._preset_sigmas.clone()
            
        raise ValueError(
            f"Dynamic timestep interpolation prohibited on distilled pipeline. "
            f"Fixed schedule required: {self._preset_sigmas.tolist()}"
        )
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:03:52.081Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796533432081",
    "title": "Embedded Trajectory Schedule Immutability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen-image-2.1-turbo-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "bfcfd9f10f1ae3ceeaaf3218a27853e83090a049d9eea892e9e5929b498c1fdc"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:03:52.081Z"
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
  "auth_token": "ed8d847b7a8018b9dc949916013bbf40eddf3fc559b4134b8197f5bd03d332b9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
