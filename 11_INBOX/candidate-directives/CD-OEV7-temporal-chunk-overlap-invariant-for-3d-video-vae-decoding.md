# Candidate Directive: [CD-OEV7] Temporal Chunk-Overlap Invariant for 3D Video VAE Decoding

<!-- PROVENANCE_START
{
  "source_repository": "hf-ifm-pan2-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T15:49:06.235Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ifm-pan2-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ifm-pan2-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T15:49:06.235Z`  
> **Learning ID**: `LEARN-EVO-hf-ifm-pan2-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When decompressing spatiotemporal video latents exceeding device VRAM boundaries, the VAE decoding loop MUST employ 3D causal sliding-window chunking where temporal window overlaps ($k_{overlap} \ge 2$ temporal latent slices) are linearly cross-faded in pixel space or latent feature space. The decoder MUST NOT process temporal slices independently with naive concatenation along the frame dimension.

**WHY**:
3D causal convolutional layers in video VAEs (such as the Wan 2.2 VAE) maintain causal temporal receptive fields. Slicing latents along the temporal axis without state warm-up or overlapping window cross-fading results in high-frequency temporal seam flickers, luminance discontinuities, and phase artifacts across chunk boundaries.

**WHEN TO APPLY**:
- High-resolution, multi-second video inference (e.g., 20-second 720p at 16/24 fps) using 3D spatial-temporal VAE architectures.
- Low-memory environments where full sequence tensor $Z \in \mathbb{R}^{B \times C \times T \times H \times W}$ cannot be unpacked into 16-bit RGB video tensors simultaneously.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def decode_causal_latents_chunked(
    vae_decoder,
    latents: torch.Tensor,  # (B, C, T_lat, H_lat, W_lat)
    chunk_size: int = 8,
    overlap: int = 2
) -> torch.Tensor:
    B, C, T_lat, H_lat, W_lat = latents.shape
    stride = chunk_size - overlap
    assert overlap > 0, "Temporal overlap must be at least 1 frame to ensure causal continuity"
    assert chunk_size > overlap, "Chunk size must exceed overlap"

    decoded_frames = []
    weight_masks = []
    
    # Calculate output temporal dimension based on temporal downsampling factor (e.g. 4x)
    temporal_scale = getattr(vae_decoder, "temporal_scale_factor", 4)
    expected_output_frames = (T_lat - 1) * temporal_scale + 1
    
    output_canvas = None
    weight_canvas = None

    for start_idx in range(0, T_lat, stride):
        end_idx = min(start_idx + chunk_size, T_lat)
        chunk = latents[:, :, start_idx:end_idx, :, :]
        
        # Decode chunk
        with torch.no_grad():
            decoded_chunk = vae_decoder.decode(chunk)  # (B, 3, T_chunk_pixels, H_pix, W_pix)
            
        t_pixels = decoded_chunk.shape[2]
        pixel_start = start_idx * temporal_scale
        pixel_end = pixel_start + t_pixels
        
        if output_canvas is None:
            _, c_out, _, h_out, w_out = decoded_chunk.shape

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T15:49:06.499Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798732146499",
    "title": "Temporal Chunk-Overlap Invariant for 3D Video VAE Decoding",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ifm-pan2-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f4df48ffb1c4f40091d5ddf10353c359228b7068eb457fdd8842e40433eb6d28"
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
        "Harvested/verified timestamp recorded: 2026-12-31T15:49:06.499Z"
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
  "auth_token": "178cbb196a3479c3d5d93f2ad877eac2deed644aa606fc80cc2c42bed0045426"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
