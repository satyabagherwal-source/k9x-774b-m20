# Candidate Directive: [CD-1RQ3] Codec Stride Exact Factorization Product Invariant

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
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
In neural audio codec and continuous speech foundation architectures, the product of downsampling/upsampling stride ratios MUST be algebraically identical to the hardware audio frame length (`frame_samples`). Any padding, truncation, or fractional downsampling across frame boundaries MUST NOT be used.
**WHY**:
If $\prod_{i} R_i \neq \text{frame\_samples}$, edge frames generate boundary artifacts, temporal drift accumulates across streaming chunks, and the latent representations require non-causal padding or window overlap-add buffers that introduce boundary phase discontinuities and clicks during real-time streaming audio playback.
**WHEN TO APPLY**:
Audio autoencoders, real-time convolutional neural vocoders, and streaming speech-to-speech codec designs.
**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Sequence
import math

class CodecStrideContract:
    """
    Guarantees mathematically bounded, zero-padding temporal alignment
    between raw PCM streams and latent sequence frames.
    """
    @staticmethod
    def validate_codec_factors(ratios: Sequence[int], frame_samples: int, sample_rate: int, target_hz: float):
        calculated_factor = math.prod(ratios)
        if calculated_factor != frame_samples:
            raise ValueError(
                f"Stride product violation: prod({ratios}) = {calculated_factor} != frame_samples {frame_samples}"
            )
        
        derived_frame_rate = sample_rate / frame_samples
        if not math.isclose(derived_frame_rate, target_hz, rel_tol=1e-4):
            raise ValueError(
                f"Frame rate mismatch: {sample_rate} / {frame_samples} = {derived_frame_rate} Hz != {target_hz} Hz"
            )

# Haru-4B Contract Validation:
# ratios = [8, 5, 5, 4, 2, 2] -> 8 * 5 * 5 * 4 * 2 * 2 = 3200
# 24000 / 3200 = 7.5 Hz -> frame duration = 1 / 7.5 = 133.333 ms
CodecStrideContract.validate_codec_factors(
    ratios=[8, 5, 5, 4, 2, 2],
    frame_samples=3200,
    sample_rate=24000,
    target_hz=7.5
)
```
**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Using arbitrary ratios requiring non-causal padding or reflection
# E.g., ratios = [8, 6, 5, 4, 2, 2] -> product = 3840
# For a 3200-sample chunk, this mandates zero-padding to 3840,
# causing spectral smear and boundary discontinuities when unpadded.
def bad_audio_encode(pcm_chunk, model):
    pad_len = 3840 - pcm_chunk.shape[-1]
    padded = torch.nn.functional.pad(pcm_chunk, (0, pad_len)) # VIOLATES CAUSAL STREAMING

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
    "title": "Codec Stride Exact Factorization Product Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-higurashi-ai-haru-4b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "973f70435e0c7857a3be7ba0f2ad97bc60b50008109256da10940d96fbf81645"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
  "auth_token": "791d38a25a7cabd55fc4214f93515ab88ac74c4d7bdd55a26da3c58db4c524e0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
