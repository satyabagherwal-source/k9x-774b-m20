# Candidate Directive: [CD-WER9] Invertible Geometric Conversions with Degeneracy Guards

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io-rerun-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:35:22.489Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-rerun-io-rerun-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io-rerun-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:35:22.489Z`  
> **Learning ID**: `LEARN-EVO-rerun-io-rerun-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
Any conversion from an unbounded geometric representation (such as axis-angle, Euler angles, or directional vectors) to a bounded, normalized representation (such as unit quaternions or unit vectors) MUST be defined as a fallible conversion (`TryFrom` / `TryInto`), and MUST reject non-finite values, zero-magnitude vectors, and magnitudes that underflow or overflow IEEE 754 precision limits before calculating reciprocals or trigonometric values.

**WHY**:
Allowing infallible conversions (`From` / `Into`) on unnormalized vectors or non-finite inputs leads to silent propagation of `NaN` or unnormalized quaternions. Downstream physics engines, spatial transforms, and GPU shader pipelines rely on the invariant $\lVert q \rVert = 1.0$. If a quaternion is not normalized, rotation matrices computed via $R(q)$ warp coordinate space, scale objects uncontrollably, or introduce division-by-zero crashes in WebGPU/OpenGL shaders.

**WHEN TO APPLY**:
Apply to all spatial math libraries, robotics kinematic pipelines, computer vision transformations, and vector algebra modules handling user-supplied or network-ingested transform matrices and orientations.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
#[cfg(feature = "mint")]
impl TryFrom<RotationAxisAngle> for mint::Quaternion<f32> {
    type Error = ();

    #[inline]
    fn try_from(val: RotationAxisAngle) -> Result<Self, ()> {
        let [x, y, z] = val.axis.0;
        let squared_length = x * x + y * y + z * z;
        let length_recip = squared_length.sqrt().recip();
        
        // Explicitly guard against division by zero, subnormal underflow, and NaN/Inf
        if 0.0 < length_recip && length_recip.is_finite() {
            let (sin, cos) = (val.angle.radians() * 0.5).sin_cos();
            let [x, y, z] = [x, y, z].map(|v| v * length_recip * sin);
            Ok([x, y, z, cos].into())
        } else {
            Err(())
        }
    }
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Infallible conversion assuming valid inputs.
// Produces unnormalized quaternions when ||axis|| != 1.0,
// and produces [NaN, NaN, NaN, cos] when axis is [0.0, 0.0, 0.0].
impl From<RotationAxisAngle> for mint::Quaternion<f32> {
    #[inline]
    fn from(val: RotationAxisAngle) -> Self {
        let (s, c) = (val.angle.radians() * 0.5).sin_cos();
        // BUG: Non-unit axis multiplies directly into quaternion components without normalization
        [val.axis.x() * s, val.axis.y() * s, val.axis.z() * s, c].into()
    }
}
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:22.675Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669322675",
    "title": "Invertible Geometric Conversions with Degeneracy Guards",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io-rerun-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "421ef650f8bdad9c37be93cf86ff069e364f8a821b0668c867acd34b60dacd72"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:22.675Z"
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
  "auth_token": "d4be2887482414961670c5417560f0d53fcc2f4c8f78d5e76ee0f9202c056c9e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
