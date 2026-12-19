# Candidate Directive: [CD-XFHC] Physical Rigidity Preservation under Artificial Camera Rotations

<!-- PROVENANCE_START
{
  "source_repository": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T15:36:04.303Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-pablodawson-minimax-h3-360-orbit-lora-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T15:36:04.303Z`  
> **Learning ID**: `LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When rendering synthetic camera transformations via video generative models, the prompt conditioning **MUST** explicitly enumerate and freeze the dynamic degrees of freedom (gravity, hydrodynamics, particulate suspension, structural deformations) to prevent the diffusion backbone from treating camera translation as scene temporal progression.

**WHY**:
Diffusion transformers trained on natural video possess an inductive bias associating temporal advancement ($\Delta t$) with physical kinetics (falling droplets, hair movement, cloth dynamics). When forcing large viewpoint displacements ($\Delta \theta \approx 360^\circ$) over short temporal sequences, the model attempts to advance physical time concurrently, destroying 3D spatial coherence and introducing morphing artifacts.

**WHEN TO APPLY**:
- "Frozen-time", "Bullet-time", or photogrammetric turntable view synthesis.
- Gaussian splatting / NeRF synthetic training pipelines.
- Synthetic dataset generation for spatial AI agents.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import List

@dataclass(frozen=True)
class RigidSceneConstraints:
    world_position_lock: bool = True
    orientation_lock: bool = True
    pose_lock: bool = True
    hydrodynamic_lock: bool = True
    parallactic_motion_only: bool = True

    def build_enforcement_tokens(self) -> List[str]:
        tokens = []
        if self.world_position_lock:
            tokens.append("Preserve world position, orientation, shape, and pose.")
        if self.hydrodynamic_lock:
            tokens.append("Fluids, droplets, airborne particles, and cloth are frozen static.")
        if self.parallactic_motion_only:
            tokens.append("Camera parallax is the only source of apparent movement.")
        return tokens

def construct_frozen_orbit_conditioning(user_prompt: str, constraints: RigidSceneConstraints) -> str:
    tokens = constraints.build_enforcement_tokens()
    prefix = "One frozen instant. Only the camera moves in a continuous orbit."
    return f"{prefix} {' '.join(tokens)} Subject context: {user_prompt}"
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Permitting standard temporal action verbs in camera-orbit prompts
def create_orbit_prompt_bad(user_prompt: str) -> str:
    # Adding words like "moving around", "acting", or omitting kinetic freeze
    # triggers physics simulation engines in the latent space, warping the geometry.
    return f"360 camera orbit around {user_prompt}, action shot, dynamic movement"
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T15:36:04.511Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797694564511",
    "title": "Physical Rigidity Preservation under Artificial Camera Rotations",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3554fbb8914a249d8107d0f1bc0dcae3a0f9b479f88ac83e5b13663ccb865746"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-19T15:36:04.511Z"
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
  "auth_token": "e691b12646483bf45dd9159e6636809b653704f97581c51391d9c9ea149b04a3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
