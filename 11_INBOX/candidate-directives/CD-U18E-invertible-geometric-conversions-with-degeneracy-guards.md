# Candidate Directive: [CD-U18E] Invertible Geometric Conversions with Degeneracy Guards

<!-- PROVENANCE_START
{
  "source_repository": "rerun-io/rerun",
  "source_url": "https://github.com/rerun-io/rerun",
  "source_version": "7cfad537",
  "license": "Apache-2.0",
  "timestamp": "2026-12-19T08:33:31.838Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-rerun-io-rerun",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [rerun-io/rerun](https://github.com/rerun-io/rerun) (Revision: `7cfad537`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-19T08:33:31.838Z`  
> **Learning ID**: `learn-github-rerun-io-rerun`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```rust
#[test]
fn test_rotation_axis_angle_conversion_invariants() {
    use std::f32::consts::PI;
    let make_quat = |axis: [f32; 3]| {
        let rotation = RotationAxisAngle::new(axis, Angle::from_radians(PI));
        mint::Quaternion::<f32>::try_from(rotation)
    };

    // Valid vectors normalize identically regardless of magnitude
    assert!(make_quat([0.0, 0.0, 1.0]).is_ok());
    assert_eq!(make_quat([0.0, 0.0, 2.0]), make_quat([0.0, 0.0, 1.0]));

    // Degenerate inputs MUST fail
    assert_eq!(make_quat([0.0, 0.0, 0.0]), Err(()));
    assert_eq!(make_quat([0.0, f32::NAN, 0.0]), Err(()));
    assert_eq!(make_quat([0.0, f32::INFINITY, 0.0]), Err(()));
    assert_eq!(make_quat([f32::MIN_POSITIVE * 1e-20, 0.0, 0.0]), Err(()));
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:33:31.836Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669211836",
    "title": "Invertible Geometric Conversions with Degeneracy Guards",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "rerun-io/rerun",
    "source_uri": "https://github.com/rerun-io/rerun",
    "source_version": "HEAD",
    "content_hash": "f8300bb43913d26341aa6eff9c2bc032c117511dee476a48722f238b2dc43eec"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/5)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:33:31.836Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "cdb6d24cd63c6464e5068e22d65c4f894854162a8339492f1e1111009785edd3"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
