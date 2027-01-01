# Candidate Directive: [CD-Q6Q6] Zero-Padding Suppression in Causal Audio Feature Pipelines

<!-- PROVENANCE_START
{
  "source_repository": "hf-ai-sage-gigaam-v4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:06:14.814Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ai-sage-gigaam-v4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ai-sage-gigaam-v4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:06:14.814Z`  
> **Learning ID**: `LEARN-EVO-hf-ai-sage-gigaam-v4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain B

## Original Learning Payload (100% Preserved)
**RULE**:
Audio preprocessors feeding causal streaming neural network models **MUST NOT** set `center=True` in Short-Time Fourier Transform (STFT) operations and **MUST NOT** perform symmetric temporal reflection padding.

**WHY**:
Standard DSP libraries (such as `librosa.stft` or `torch.stft`) default to `center=True`, which symmetrically pads the raw audio signal by $\lfloor n_{\text{fft}} / 2 \rfloor$ samples on both sides. In a streaming model running at 16 kHz with $n_{\text{fft}} = 320$, this introduces a $10\,\text{ms}$ implicit lookahead into future samples that do not yet exist in the hardware ring buffer. In deployment, this produces a structural mismatch between training-time features (which had access to future boundary samples) and real-time streaming chunks (which pad with zeros or stale history), degrading recognition accuracy (WER).

**WHEN TO APPLY**:
Any speech-to-text, audio classification, or voice activity detection pipeline operating under streaming, low-latency, or causal inference constraints.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torchaudio

class CausalFeatureExtractor(torch.nn.Module):
    def __init__(self, sample_rate: int = 16000, n_fft: int = 320, hop_length: int = 160, n_mels: int = 64):
        super().__init__()
        self.n_fft = n_fft
        self.hop_length = hop_length
        # Enforce center=False to prevent future lookahead
        self.mel_spectrogram = torchaudio.transforms.MelSpectrogram(
            sample_rate=sample_rate,
            n_fft=n_fft,
            win_length=n_fft,
            hop_length=hop_length,
            center=False,
            pad_mode="reflect", # Ignored when center=False, but explicitly suppressed
            power=2.0,
            n_mels=n_mels,
            mel_scale="htk"
        )

    def forward(self, pcm_chunk: torch.Tensor) -> torch.Tensor:
        # Invariant: Input length must satisfy minimum window requirement
        if pcm_chunk.size(-1) < self.n_fft:
            raise ValueError(
                f"Audio chunk length ({pcm_chunk.size(-1)}) must be >= n_fft ({self.n_fft}) "
                f"when center=False causal extraction is enforced."
            )
        mel = self.mel_spectrogram(pcm_chunk)
        return torch.log(torch.clamp(mel, min=1e-5))
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Default STFT parameters leaking future context
spectrogram = torch.stft(
    signal,
    n_fft=320,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:06:15.053Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798794375053",
    "title": "Zero-Padding Suppression in Causal Audio Feature Pipelines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ai-sage-gigaam-v4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6227b6160b71db0bcb961b3d8da9d2f83148b13b6ad1e9b30665686c9d8b6fad"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:06:15.053Z"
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
  "auth_token": "4eb494c44612a5d19c0b144a05400b7c37583368f29f922f9a13578c212810bf"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
