# Candidate Directive: [CD-GQA4] Monotonic Action Schedule Verification Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-ifm-pan2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T09:43:49.332Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ifm-pan2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ifm-pan2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T09:43:49.332Z`  
> **Learning ID**: `LEARN-EVO-hf-ifm-pan2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Any structured action schedule feeding an action-conditioned world model **MUST** pass strict validation for monotonic, non-overlapping or explicitly valid concurrent time intervals, bounded within $[0.0, T_{\max}]$. Floating-point timestamps **MUST** be quantized to discrete latent frame ticks before injection into diffusion cross-attention layers.

**WHY**:
Floating-point rounding drifts (e.g., $1.99999999$ vs $2.00000001$) cause sorting inversions in temporal token sequences. If an action's `start_time` resolves after its `end_time` due to IEEE-754 precision drift, the MMDiT cross-attention layer maps conditioning vectors onto inverted temporal positional embeddings, triggering high-frequency visual tearing or catastrophic latent divergence (NaN cascades).

**WHEN TO APPLY**:
Mandatory at the interface between the Conceptual Reasoning LLM output and the Perceptual Diffusion conditioning pipeline.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from pydantic import BaseModel, Field, model_validator
import math

class ActionSegment(BaseModel):
    actor_id: str
    action_type: str
    start_sec: float = Field(ge=0.0)
    end_sec: float = Field(gt=0.0)
    
    @model_validator(mode='after')
    def validate_duration_and_quantize(self):
        EPSILON = 1e-4
        if self.end_sec - self.start_sec < EPSILON:
            raise ValueError(f"Degenerate action interval: [{self.start_sec}, {self.end_sec}]")
        return self

class GroundedWorldPlan(BaseModel):
    max_duration_sec: float = 20.0
    fps: int = 24
    temporal_downsample_factor: int = 4  # VAE temporal compression (e.g., Wan 2.2)
    actions: list[ActionSegment]

    @model_validator(mode='after')
    def enforce_temporal_invariants(self):
        total_latent_frames = math.floor(self.max_duration_sec * self.fps / self.temporal_downsample_factor)
        
        for action in self.actions:
            if action.end_sec > self.max_duration_sec:
                raise ValueError(f"Action extends past boundary: {action.end_sec} > {self.max_duration_sec}")
            
            # Deterministic quantization to latent frame coordinates
            latent_start = math.floor(action.start_sec * self.fps / self.temporal_downsample_factor)
            latent_end = math.ceil(action.end_sec * self.fps / self.temporal_downsample_factor)
            
            if latent_start >= latent_end:
                raise ValueError(f"Quantization collapsed action interval to zero frames: {latent_start} >= {latent_end}")
            if latent_end > total_latent_frames:
                raise ValueError(f"Latent index out of bounds: {latent_end} > {total_latent_frames}")

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T09:43:49.516Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797500629516",
    "title": "Monotonic Action Schedule Verification Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ifm-pan2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dfe85678d5899f51fb8237f464ed805c956519b2b43f6843a344a27372c1f926"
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
        "Harvested/verified timestamp recorded: 2026-12-17T09:43:49.516Z"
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
  "auth_token": "631e962949c0971b0d39ef2fa48c447ed72ba18d28071da80e58d20660c124a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
