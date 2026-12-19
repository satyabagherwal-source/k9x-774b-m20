# Candidate Directive: [CD-WCXE] Audio Preprocessing Channel Invariant Verification

<!-- PROVENANCE_START
{
  "source_repository": "hf-openai-whisper-large-v3-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:35:20.106Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openai-whisper-large-v3-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openai-whisper-large-v3-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:35:20.106Z`  
> **Learning ID**: `LEARN-EVO-hf-openai-whisper-large-v3-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Codebases processing acoustic spectral inputs into deep neural networks MUST assert exact channel matching between feature extractors and model config prior to tensor allocation, and MUST reject dynamic reshaping that silently folds channel mismatches into batch or time axes.

**WHY**:
Upgrading from Whisper-large-v2 (80 Mel channels) to Whisper-large-v3 (128 Mel channels) causes a silent runtime shape corruption if feature extractors are instantiated via generic defaults or frozen caches. In PyTorch, an unvalidated tensor of shape `[B, 80, 3000]` passed into a `Conv1d(128, 1280, ...)` raises a cryptic `RuntimeError: Given groups=1, weight of size [1280, 128, 3], expected input[1, 80, 3000] to have 128 channels, but got 80 channels instead`. If code uses generic linear transformations or unaligned flat buffers, channels can be folded into temporal strides, causing catastrophic garbage hallucination without an outright runtime crash.

**WHEN TO APPLY**:
Apply in all audio/multimodal inference pipelines, feature extraction layers, and model wrapper classes handling Mel filterbanks, STFT outputs, or multi-channel sensor arrays.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from dataclasses import dataclass
from typing import Dict, Any
import torch
import torch.nn as nn

@dataclass(frozen=True)
class AudioFeatureContract:
    expected_mel_bins: int
    expected_sample_rate: int
    hop_length: int
    n_fft: int

def validate_and_extract_features(
    raw_audio: torch.Tensor,
    feature_extractor_config: Dict[str, Any],
    contract: AudioFeatureContract
) -> torch.Tensor:
    # 1. Assert sample rate invariant
    sample_rate = feature_extractor_config.get("sampling_rate", 16000)
    if sample_rate != contract.expected_sample_rate:
        raise ValueError(
            f"Invariant Violation: Expected sample rate {contract.expected_sample_rate}, "
            f"got {sample_rate}."
        )

    # 2. Assert Mel bins invariant
    actual_mel_bins = feature_extractor_config.get("feature_size", 128)
    if actual_mel_bins != contract.expected_mel_bins:
        raise ValueError(
            f"Mel Bins Mismatch: Extractor configured for {actual_mel_bins} bins, "
            f"but model architecture strictly requires {contract.expected_mel_bins} bins."
        )

    # 3. Simulate or extract log-mel spectrogram [Batch, Mel_Bins, Time_Frames]
    # Invariant: Tensor must be 3-dimensional with exact channel rank
    features = raw_audio # Mock placeholder for extracted spectral tensor
    if features.dim() != 3 or features.shape[1] != contract.expected_mel_bins:
        raise ValueError(

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:20.302Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669320302",
    "title": "Audio Preprocessing Channel Invariant Verification",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-whisper-large-v3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a5eb5b03216a5a573e021a9fa409515ad513d6289d3bfaf92dbea9429cbb3e94"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:20.303Z"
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
  "auth_token": "a0ab7061b301d7f5a3b5debdb654d54037de2eca62ffe48d8aa396f88ed780c0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
