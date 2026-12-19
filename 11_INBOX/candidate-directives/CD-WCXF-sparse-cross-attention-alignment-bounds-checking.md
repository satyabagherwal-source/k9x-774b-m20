# Candidate Directive: [CD-WCXF] Sparse Cross-Attention Alignment Bounds Checking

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
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Systems extracting cross-attention maps for dynamic time warping (DTW) and timestamp extraction MUST validate that declared alignment head indices exist within the bounds `0 <= layer < num_hidden_layers` and `0 <= head < decoder_attention_heads` prior to runtime tensor indexing, and MUST NOT compute alignments across all heads or invalid coordinate pairs.

**WHY**:
`generation_config.json` in `whisper-large-v3` explicitly specifies:
```json
"alignment_heads": [[7, 0], [10, 17], [12, 18], [13, 12], [16, 1], [17, 14], [19, 11], [21, 4], [24, 1], [25, 6]]
```
Whisper architectures differ across sizes (tiny/base have 4 to 6 layers/heads; large has 32 layers and 20 heads). Hardcoding alignment heads or loading large-v3 configs into smaller distillation architectures (`whisper-small`, `whisper-base`) triggers silent memory out-of-bounds indexing or fatal CUDA kernel asserts (`CUDA error: device-side assert triggered`) inside `torch.gather` or attention map slicing operations.

**WHEN TO APPLY**:
Any word-level timestamp generation, subtitle generation, or audio alignment subsystem in Hugging Face Transformers, faster-whisper, WhisperX, or custom C++/CUDA runtimes.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Tuple
import torch

def extract_alignment_heads(
    cross_attentions: Tuple[torch.Tensor, ...], 
    alignment_heads: List[Tuple[int, int]],
    num_layers: int,
    num_heads: int
) -> torch.Tensor:
    """
    Extracts cross-attention maps from designated alignment heads.
    cross_attentions: Tuple of length `num_layers`, each tensor of shape [Batch, Heads, Q_len, K_len]
    """
    for layer_idx, head_idx in alignment_heads:
        if not (0 <= layer_idx < num_layers):
            raise IndexError(
                f"Alignment layer index out of bounds: {layer_idx} not in [0, {num_layers - 1}]"
            )
        if not (0 <= head_idx < num_heads):
            raise IndexError(
                f"Alignment head index out of bounds: {head_idx} not in [0, {num_heads - 1}]"
            )

    selected_attentions = []
    for layer_idx, head_idx in alignment_heads:
        # Shape: [Batch, Q_len, K_len]
        attn = cross_attentions[layer_idx][:, head_idx, :, :]
        selected_attentions.append(attn)

    # Stack: [Batch, Num_Alignment_Heads, Q_len, K_len]
    return torch.stack(selected_attentions, dim=1).mean(dim=1)
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:35:20.307Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797669320307",
    "title": "Sparse Cross-Attention Alignment Bounds Checking",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openai-whisper-large-v3-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "645b788a594c8aba07367d2db6451dd35682de78d79aadd84101474a4d011810"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:35:20.307Z"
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
  "auth_token": "d62b71f1a3d3d27fdfdd9e568325f1a95bf878dcdca76b4b2c1946f8aac558c7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
