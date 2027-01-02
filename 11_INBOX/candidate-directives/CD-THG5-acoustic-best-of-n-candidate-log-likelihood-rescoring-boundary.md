# Candidate Directive: [CD-THG5] Acoustic Best-of-N Candidate Log-Likelihood Rescoring Boundary

<!-- PROVENANCE_START
{
  "source_repository": "hf-naklecha-caramel-2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-02T09:52:28.348Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-naklecha-caramel-2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-naklecha-caramel-2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-02T09:52:28.348Z`  
> **Learning ID**: `LEARN-EVO-hf-naklecha-caramel-2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running speculative or Best-of-N sampling on speech generation models containing discrete acoustic codebooks (e.g., FSQ or RVQ), candidate evaluation MUST be executed using normalized token-level acoustic perplexity/log-likelihood that filters out end-of-sequence (EOS) pad length distortion. Best-of-N selection MUST reject candidate waveforms that exhibit RMS energy clipping ($> -0.1\text{ dBFS}$) or sustained silence ($< -50\text{ dBFS}$ for $> 1.0\text{s}$) regardless of raw perplexity rank.

**WHY**:
Raw autoregressive log-likelihood is biased towards shorter token sequences (rewarding premature termination) or ultra-low entropy repetitive loops (rewarding continuous humming or silence). Without length-normalized scoring and acoustic validity guards, a Best-of-N selector will consistently choose corrupted audio takes that terminate early or emit repetitive high-amplitude static.

**WHEN TO APPLY**:
Any text-to-speech or audio synthesis inference loop executing rejection sampling or multi-take selection (`--best-of N`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np

def score_and_select_audio_take(
    candidates: list[dict],
    sample_rate: int = 48000,
    max_silence_duration_sec: float = 1.0
) -> dict:
    """
    candidates: list of {
        'audio': np.ndarray (float32, 1D),
        'log_probs': list[float],
        'tokens': list[int]
    }
    """
    valid_takes = []
    
    for idx, cand in enumerate(candidates):
        audio = cand['audio']
        log_probs = cand['log_probs']
        
        # 1. Filter out empty or non-finite audio
        if len(audio) == 0 or not np.isfinite(audio).all():
            continue
            
        # 2. Check for severe clipping distortion (> -0.1 dBFS ~ 0.99)
        max_amplitude = np.max(np.abs(audio))
        if max_amplitude >= 0.99:
            continue
            
        # 3. Detect long dead-silence or runaway static
        frame_len = int(sample_rate * 0.05) # 50ms frames
        if len(audio) > frame_len:
            frames = np.array_split(audio, len(audio) // frame_len)
            rms_energies = [np.sqrt(np.mean(f**2) + 1e-9) for f in frames]
            silence_run = 0
            max_silence_run = 0
            for rms in rms_energies:
                db = 20 * np.log10(rms)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-02T09:52:28.565Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798883548565",
    "title": "Acoustic Best-of-N Candidate Log-Likelihood Rescoring Boundary",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-naklecha-caramel-2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "cfcbab61809d0e4d06613ca25bc001eb4ecf94b6449d5bedea96e27847067c37"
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
        "Harvested/verified timestamp recorded: 2027-01-02T09:52:28.565Z"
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
  "auth_token": "30e3f4ea5a4c54f4fc0a235fbbd5b8a2c499b43e58dfaa66568358a9fe49ca98"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
