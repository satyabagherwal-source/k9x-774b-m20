# Candidate Directive: [CD-218K] Frozen-Time Parallax Semantic Regularization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T08:25:07.073Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-pablodawson-minimax-h3-360-orbit-lora-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T08:25:07.073Z`  
> **Learning ID**: `LEARN-EVO-hf-pablodawson-minimax-h3-360-orbit-lora-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Prompt conditioning for frozen-time camera-movement adapters MUST enforce an exhaustive kinematic invariance constraint on dynamic entities (particles, liquids, clothing, airborne objects) within the instance prompt, and MUST pair every directional camera movement directive with an explicit structural exclusion of scene object translation ($\mathbf{v}_{\text{scene}} = 0$).

**WHY**:
Diffusion models trained on internet video datasets correlate high temporal camera velocity with physical momentum (e.g., gravity causing suspended objects to drop, cloth fluttering, liquid splashing). Without explicit semantic anchoring that forces scene freeze, the cross-attention layers hallucinate physical time progression during the camera orbit, violating 3D consistency and breaking Gaussian splatting alignment.

**WHEN TO APPLY**:
Any frozen-time, "bullet-time", or orbit synthesis across generative video diffusion backbones (MiniMax, SVD, Wan2.1, CogVideoX).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass

@dataclass(frozen=True)
class FrozenOrbitPromptEnforcer:
    BASE_INVARIANT: str = (
        "One frozen instant. Only the camera moves. In a continuous 360 orbit. "
        "Preserve every person and object in exactly the same world position, "
        "orientation, shape and pose throughout the shot. Airborne objects remain "
        "suspended at the captured height and angle: no wobbling, shaking, spinning, "
        "drifting, falling or continued action. Keep faces, hands, clothing, liquids "
        "and the background motionless while retaining their natural appearance. "
        "Camera parallax is the only source of apparent movement. No cuts, zoom, "
        "morphing or added objects."
    )

    @classmethod
    def compose_prompt(cls, user_scene_description: str) -> str:
        """
        Appends user description to invariant frozen prompt with strict deduplication
        and negative motion enforcement.
        """
        sanitized_description = " ".join(user_scene_description.strip().split())
        return f"{cls.BASE_INVARIANT} Scene context: {sanitized_description}"
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Using brief, unconstrained camera prompts
bad_prompt = "360 orbit around the skater doing a jump"
# FAILS: Model interprets time as advancing. The skater lands the jump,
# wheels rotate, hair flows, and when the camera reaches 360 degrees, 
# the pose does NOT match frame 0, breaking the loop closure entirely.
```

**VERIFICATION METHOD**:
Execute prompt token invariant verification through a deterministic parsing harness:
```python
def test_frozen_prompt_integrity():

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T08:25:07.267Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798359907267",
    "title": "Frozen-Time Parallax Semantic Regularization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-pablodawson-minimax-h3-360-orbit-lora-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d014b605a91e6c4fd6d004ca503c659eec31658e7fa192f93f4dd7f320b73365"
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
        "Harvested/verified timestamp recorded: 2026-12-27T08:25:07.267Z"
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
  "auth_token": "161080e48d12e5a64c77689587b11dd5657cee18bc5418ddc2ec12dfac123ec1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
