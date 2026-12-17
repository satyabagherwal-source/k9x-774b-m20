# Candidate Directive: [CD-6VLR] Time-Frequency Dual-Axis State-Space (Mamba) Invariant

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
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When utilizing continuous-time State-Space Models (SSMs) such as Mamba for 2D audio representations (Time $\times$ Frequency), the architecture MUST separate sequence progression into orthogonal 1D passes (Time-Mamba followed by Frequency-Mamba) AND MUST strictly enforce bounded convolution kernel widths (`d_conv <= 4`) with causal padding on the time axis to prevent future frame leakage during streaming inference.

**WHY**:
Audio spectrograms have fundamentally different inductive biases along the time and frequency axes: time represents causal sequential dynamics (phonemes, transitions), while frequency represents non-causal harmonic structure (fundamental frequency $F_0$, overtones, formants). Flattening $T \times F$ into a single 1D sequence causes the SSM state matrix ($A$) to lose local harmonic topology, while increasing compute complexity from $\mathcal{O}(B \cdot T \cdot F \cdot d)$ to $\mathcal{O}(B \cdot (TF) \cdot d)$, destroying streaming capability.

**WHEN TO APPLY**:
Audio separation, speech enhancement, multi-channel acoustic processing, and spectrogram-based generative modeling using Selective State-Space backbones (`mamba-ssm`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
from mamba_ssm import Mamba

class TFMambaBlock(nn.Module):
    """
    Time-Frequency Mamba (TF-Mamba) Block.
    Executes decoupled SSM modeling over Time and Frequency dimensions.
    """
    def __init__(self, d_model: int = 64, d_state: int = 16, d_conv: int = 4, expand: int = 4):
        super().__init__()
        self.d_model = d_model
        
        # Time-axis SSM: Causal sequence tracking across time frames
        self.time_norm = nn.LayerNorm(d_model, eps=1e-5)
        self.time_mamba = Mamba(
            d_model=d_model,
            d_state=d_state,
            d_conv=d_conv,
            expand=expand,
            bimamba_type=None  # Causal along time
        )
        
        # Frequency-axis SSM: Bidirectional modeling across harmonic frequency bins
        self.freq_norm = nn.LayerNorm(d_model, eps=1e-5)
        self.freq_mamba = Mamba(
            d_model=d_model,
            d_state=d_state,
            d_conv=d_conv,
            expand=expand,
            bimamba_type="v2"  # Bidirectional across frequency bins
        )

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        """
        Args:
            x: Tensor of shape (Batch, Channels, FreqBins, TimeSteps)
        Returns:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T00:16:17.534Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797466577534",
    "title": "Time-Frequency Dual-Axis State-Space (Mamba) Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nvidia-nvidia-nemotronlabs-re-use-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ea77a6b68a7084ec48db6370cbee6588d3f713d1c58084e76b2f214f4f6274ef"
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
        "Harvested/verified timestamp recorded: 2026-12-17T00:16:17.534Z"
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
  "auth_token": "7258dd60b723e351428f9e0a653dc2067dc165bd4bfe134351de4420e0c38bcc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
