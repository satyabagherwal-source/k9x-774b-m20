# Candidate Directive: [CD-2QNA] Temporal Latent Budget Allocation for Constrained Video Transformers

<!-- PROVENANCE_START
{
  "source_repository": "hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T20:12:11.267Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T20:12:11.267Z`  
> **Learning ID**: `LEARN-EVO-hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Video frame ingestion pipelines MUST enforce a fixed upper bound on total frame latents ($T \times L \le C_{\text{visual}}$) through dynamic uniform temporal downsampling prior to vision encoder forward passes. When feeding inputs to a fixed-latent resampler (e.g. `resampler_n_latents = 64`), the pipeline MUST reject or subsample video inputs whose frame count $T$ exceeds $\lfloor \frac{\text{max\_context} - \text{text\_tokens}}{64} \rfloor$.

**WHY**:
In models with tight context windows (`max_position_embeddings: 8192`) and micro backbones (`hidden_size: 576`), feeding long unconstrained video frame rates (e.g., 30 fps over 60 seconds = 1800 frames) yields $1800 \times 64 = 115,200$ tokens, exceeding the positional embedding table by 14x. RoPE (Rotary Position Embeddings) scaling without proper frame subsampling causes severe context corruption, GPU out-of-memory errors, and silent failure via cross-attention matrix overflow.

**WHEN TO APPLY**:
Multimodal ingestion layers processing arbitrary video containers (MP4, MKV, AVI) or high-frequency frame streams targeted at small vision models (< 1B parameters).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import numpy as np
from typing import List

def sample_video_frames_within_budget(
    total_available_frames: int,
    max_position_embeddings: int = 8192,
    reserved_text_tokens: int = 2048,
    latents_per_frame: int = 64
) -> List[int]:
    """
    Computes strict frame indices ensuring visual tokens do not saturate the context budget.
    """
    assert latents_per_frame > 0, "Latents per frame must be non-zero"
    assert max_position_embeddings > reserved_text_tokens, "Reserved text tokens exceed context"

    max_visual_tokens = max_position_embeddings - reserved_text_tokens
    max_allowed_frames = max_visual_tokens // latents_per_frame
    
    if total_available_frames <= 0:
        return []
    
    if total_available_frames <= max_allowed_frames:
        return list(range(total_available_frames))
    
    # Deterministic uniform strided downsampling
    indices = np.linspace(0, total_available_frames - 1, num=max_allowed_frames, dtype=int)
    # Deduplicate while preserving order (guard against rounding collisions on small clips)
    seen = set()
    deduped = []
    for idx in indices:
        if idx not in seen:
            deduped.append(int(idx))
            seen.add(idx)
    return deduped
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T20:12:11.493Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798747931493",
    "title": "Temporal Latent Budget Allocation for Constrained Video Transformers",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huggingfacetb-smolvlm2-256m-video-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2f4d7e0d26bf32a469e50455b2f41af48a13a6b431adf89dbee777c87913cd12"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-31T20:12:11.493Z"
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
  "auth_token": "a5fa97a7ff3681417af2ef53dec55afac804c6e648e7a854ebb62be3fbddf3b1"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
