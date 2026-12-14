# Candidate Directive: [CD-JG0N] Heterogeneous Audio-Visual Time-Base Alignment & Prefix Injection Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-francisring-prism-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-14T09:26:55.536Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-francisring-prism-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-francisring-prism-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-14T09:26:55.536Z`  
> **Learning ID**: `LEARN-EVO-hf-francisring-prism-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In joint video-audio diffusion transformers supporting variable prefix conditioning (`random_prefix_frames: true`), the audio prefix mask **MUST** be derived strictly through integer arithmetic using the greatest common divisor (GCD) of the video frame step and audio sample stride. Floating-point division and downstream rounding to find audio-video synchronization boundaries **MUST NEVER** be used.

**WHY**:
Video frame rates (e.g., 24 fps $\rightarrow 41.666...$ ms/frame) and audio sampling rates (e.g., 44.1 kHz or 24 kHz spectrogram hops $\rightarrow$ e.g., 10 ms/frame) drift when computed using IEEE 754 floating-point operations. Over long sequences (e.g., native 2K 120-frame generation), cumulative float rounding errors introduce off-by-one frame misalignments. When injecting prefix frames (`random_prefix_frames`), an off-by-one audio token shift creates a phase discontinuity in the vocoder latent space, producing high-frequency audio clicking artifacts and video-audio desynchronization.

**WHEN TO APPLY**:
Any multimodal system generating joint audio and video tokens conditioned on variable prefix frames, context-extension windows, or cross-attention temporal alignments.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import math
from typing import NamedTuple

class MultimodalPrefixBoundary(NamedTuple):
    video_prefix_tokens: int
    audio_prefix_tokens: int
    video_time_ns: int
    audio_time_ns: int

def compute_multimodal_prefix_tokens(
    num_prefix_frames: int,
    fps_numerator: int,
    fps_denominator: int,
    audio_sample_rate: int,
    audio_hop_length: int,
    video_tokens_per_frame: int,
    audio_tokens_per_hop: int = 1
) -> MultimodalPrefixBoundary:
    """
    Computes precise prefix token counts using integer nanosecond arithmetic.
    Eliminates floating-point drift across video frames and audio spectrogram frames.
    
    Invariants:
    - Nanosecond time base preserves exact temporal correspondence.
    - Derived audio tokens map strictly to the time interval covered by prefix frames.
    """
    assert num_prefix_frames >= 0, "Prefix frame count cannot be negative"
    assert fps_numerator > 0 and fps_denominator > 0, "Invalid frame rate"
    assert audio_sample_rate > 0 and audio_hop_length > 0, "Invalid audio spec"

    # Frame duration in nanoseconds: (denominator * 1,000,000,000) / numerator
    NS_PER_SECOND = 1_000_000_000
    total_video_time_ns = (num_prefix_frames * fps_denominator * NS_PER_SECOND) // fps_numerator

    # Audio hop duration in nanoseconds: (hop_length * 1,000,000,000) / sample_rate
    hop_duration_ns = (audio_hop_length * NS_PER_SECOND) // audio_sample_rate
    
    # Compute exact integer audio hops without floating point division

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-14T09:26:55.702Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797240415702",
    "title": "Heterogeneous Audio-Visual Time-Base Alignment & Prefix Injection Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-francisring-prism-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cf64080e6ea763e014eae8349150426769ba4fc191f7c2debcdf29e63a0cf2cf"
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
        "Harvested/verified timestamp recorded: 2026-12-14T09:26:55.702Z"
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
  "auth_token": "68616e241ea335b93682c2c17fb28e760508ef4b86807de996f53b9bbe527f75"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
