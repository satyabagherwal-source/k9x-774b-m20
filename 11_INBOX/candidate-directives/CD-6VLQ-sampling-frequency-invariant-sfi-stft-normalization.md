# Candidate Directive: [CD-6VLQ] Sampling-Frequency-Invariant (SFI) STFT Normalization

<!-- PROVENANCE_START
{
  "source_repository": "hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T00:16:17.322Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nvidia-nvidia-nemotronlabs-re-use-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T00:16:17.322Z`  
> **Learning ID**: `LEARN-EVO-hf-nvidia-nvidia-nemotronlabs-re-use-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When engineering digital signal processing (DSP) neural networks that process multi-rate inputs ($f_{in} \in [8, 48]\text{ kHz}$), the system MUST normalize STFT window length and hop length to constant physical temporal durations (in seconds), OR resample spectral representations to a canonical frequency-grid dimension before feeding the tensor into fixed-dimension backbone state layers. Models MUST NOT feed varying STFT bin counts $F = \lfloor N_{\text{fft}} / 2 \rfloor + 1$ into fixed linear projection layers without an explicit frequency interpolation or dimension-preserving feature extractor.

**WHY**:
Variable sampling rates create variable spectral dimensions if $N_{\text{fft}}$ scales with $f_s$, or variable time-resolution if $N_{\text{fft}}$ is held static. Passing unaligned frequency bins to parameter matrices expecting dimension $F_{base} = 161$ results in tensor shape mismatch exceptions during runtime, or catastrophic acoustic distortion if zero-padded naively without frequency-axis interpolation.

**WHEN TO APPLY**:
Universal audio enhancement, speech recognition frontends, hearing aid DSP algorithms, and acoustic generative models supporting multi-rate ingestion.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SFISpectrogramFrontend(nn.Module):
    """
    Sampling-Frequency-Invariant (SFI) STFT Frontend.
    Normalizes arbitrary input sampling rates into a canonical frequency-time grid.
    """
    def __init__(
        self,
        base_sr: int = 8000,
        base_n_fft: int = 320,
        base_hop_size: int = 40,
        base_win_size: int = 320,
        compress_beta: float = 2.0
    ):
        super().__init__()
        self.base_sr = base_sr
        self.base_n_fft = base_n_fft
        self.base_hop_size = base_hop_size
        self.base_win_size = base_win_size
        self.compress_beta = compress_beta
        self.target_freq_bins = (base_n_fft // 2) + 1  # 161 bins

        window = torch.hann_window(self.base_win_size)
        self.register_buffer("canonical_window", window)

    def forward(self, x: torch.Tensor, current_sr: int) -> torch.Tensor:
        """
        Args:
            x: Input audio waveform tensor of shape (Batch, Samples)
            current_sr: Current sampling rate of the batch
        Returns:
            Compressed STFT tensor of shape (Batch, 2, Channels, Time, Canonical_Freq)
        """
        if current_sr != self.base_sr:
            # Scale FFT and hop size proportionally to maintain physical time window

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T00:16:17.529Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797466577528",
    "title": "Sampling-Frequency-Invariant (SFI) STFT Normalization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "124cdcdbc767efbb8e556e42515971f2dff526e8fa4af2096e56ceb77ae8b206"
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
        "Harvested/verified timestamp recorded: 2026-12-17T00:16:17.529Z"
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
  "auth_token": "2d3323bf11e845562caaf362ad60f1c2294c1ede26b1625d57109860f6386e92"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
