# Candidate Directive: [CD-EF0B] Audio Resampling Invariant & Mel-Bin Boundary Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "hf-laion-clap-htsat-fused-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T13:49:21.442Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-laion-clap-htsat-fused-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-laion-clap-htsat-fused-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T13:49:21.442Z`  
> **Learning ID**: `LEARN-EVO-hf-laion-clap-htsat-fused-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Audio inputs passed to HTSAT-fused architectures MUST be validated and deterministically resampled to the exact target sample rate ($48\,000\text{ Hz}$) before STFT processing. Preprocessing pipelines MUST NOT dynamically infer or retain arbitrary input sample rates without explicit phase-locked interpolation.

**WHY**:
The log-mel filterbank relies on fixed frequency boundaries configured by `num_mel_bins = 64` and `spec_size = 256`. Passing non-conforming sample rates (e.g., standard speech at $16\,000\text{ Hz}$ or CD audio at $44\,100\text{ Hz}$) without conversion causes catastrophic frequency warping: the mel-filter center frequencies project onto incorrect physical acoustic spectra, generating entirely corrupted patch embeddings in stage 1 without triggering an explicit runtime shape error.

**WHEN TO APPLY**:
All audio preprocessing, pipeline ingestion, feature extraction harnesses, and inference gateways interfacing with `ClapProcessor`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torchaudio.transforms as T
import torch

class AudioSanitizer:
    TARGET_SR: int = 48_000
    MAX_DURATION_SEC: float = 10.0
    TARGET_SAMPLES: int = int(TARGET_SR * MAX_DURATION_SEC) # 480,000

    @classmethod
    def sanitize_and_resample(cls, waveform: torch.Tensor, orig_sr: int) -> torch.Tensor:
        # Invariant 1: Single-channel enforcement
        if waveform.ndim == 1:
            waveform = waveform.unsqueeze(0)
        elif waveform.ndim == 2 and waveform.shape[0] > 1:
            # Downmix multi-channel to mono
            waveform = torch.mean(waveform, dim=0, keepdim=True)
            
        # Invariant 2: Accurate anti-aliased resampling
        if orig_sr != cls.TARGET_SR:
            resampler = T.Resample(orig_freq=orig_sr, new_freq=cls.TARGET_SR, dtype=waveform.dtype)
            waveform = resampler(waveform)

        # Invariant 3: Zero-pad or deterministically truncate to 480,000 samples (10s)
        current_samples = waveform.shape[-1]
        if current_samples < cls.TARGET_SAMPLES:
            padding = cls.TARGET_SAMPLES - current_samples
            waveform = torch.nn.functional.pad(waveform, (0, padding), mode="constant", value=0.0)
        elif current_samples > cls.TARGET_SAMPLES:
            waveform = waveform[..., :cls.TARGET_SAMPLES]
            
        return waveform
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly converting to array and passing to processor with ignored SR
def bad_audio_load(file_path):
    import soundfile as sf

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T13:49:21.659Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798724961659",
    "title": "Audio Resampling Invariant & Mel-Bin Boundary Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-laion-clap-htsat-fused-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0f1a893effb26f9281cf0e890b0be8a50a7f8027fcef61691e5301b7643f388d"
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
        "Harvested/verified timestamp recorded: 2026-12-31T13:49:21.659Z"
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
  "auth_token": "186a4c25c4323c038105d90d9a99bff17468c093863abd851bef42d06b278f9d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
