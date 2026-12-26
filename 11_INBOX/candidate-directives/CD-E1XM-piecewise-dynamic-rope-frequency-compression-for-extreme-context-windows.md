# Candidate Directive: [CD-E1XM] Piecewise Dynamic RoPE Frequency Compression for Extreme Context Windows

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T12:30:44.337Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-3.1-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T12:30:44.337Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When scaling Rotary Position Embeddings (RoPE) beyond a factor of $2\times$ of the base pretraining context window, an implementation **MUST NOT** scale the entire frequency spectrum uniformly via a single linear divisor. Systems **MUST** implement piecewise dual-boundary frequency compression where frequencies corresponding to wavelengths smaller than the original context limit remain unscaled (factor $1.0$), wavelengths far exceeding the original limit are scaled by the full factor $\beta$, and intermediate wavelengths are interpolated via a smooth non-linear ramp.

**WHY**:
Uniform linear frequency scaling degrades high-frequency positional resolution. This induces attention entropy collapse on adjacent tokens, causing the model to lose token order sensitivity in short code snippets or syntax parsing. Inversely, omitting scaling on low-frequency components induces phase wrapping, where two tokens separated by $>32\text{K}$ tokens share identical rotary angles, resulting in massive attention spikes to irrelevant distant tokens and total context hallucination.

**WHEN TO APPLY**:
Apply in any transformer execution runtime (PyTorch, TensorRT-LLM, vLLM, ONNX, C++ engine) when context length exceeds the base pretraining limit (e.g., expanding from $8\text{K}$ to $128\text{K}$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def calculate_llama31_rope_frequencies(
    dim: int,
    max_position_embeddings: int = 131072,
    original_max_position_embeddings: int = 8192,
    base_theta: float = 500000.0,
    factor: float = 8.0,
    low_freq_factor: float = 1.0,
    high_freq_factor: float = 4.0,
    device: torch.device = torch.device("cpu")
) -> torch.Tensor:
    """
    Computes piecewise RoPE frequencies according to the Llama-3.1 architectural invariant.
    Maintains local token resolution while scaling global receptive field.
    """
    # 1. Base inverse frequencies: [dim // 2]
    idx = torch.arange(0, dim, 2, dtype=torch.float32, device=device)
    inv_freq = 1.0 / (base_theta ** (idx / dim))
    
    # 2. Calculate wavelength corresponding to each frequency index: lambda = 2 * pi / inv_freq
    wavelen = 2.0 * torch.pi / inv_freq
    
    # 3. Define wavelength thresholds for compression
    # low_freq_wavelen corresponds to original context boundary
    low_freq_wavelen = original_max_position_embeddings / low_freq_factor
    high_freq_wavelen = original_max_position_embeddings / high_freq_factor
    
    # 4. Piecewise calculation:
    # Condition A: wavelen > low_freq_wavelen -> completely scale by factor
    # Condition B: wavelen < high_freq_wavelen -> do not scale (factor = 1.0)
    # Condition C: between thresholds -> smooth interpolation
    
    smooth = (original_max_position_embeddings / wavelen - low_freq_factor) / (
        high_freq_factor - low_freq_factor
    )
    # Clamp to ensure smooth is in [0, 1]
    smooth = torch.clamp(smooth, min=0.0, max=1.0)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T12:30:44.550Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798288244550",
    "title": "Piecewise Dynamic RoPE Frequency Compression for Extreme Context Windows",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7f3cd67155acb5f8e0b695191d928d23b4cfd75ce0badad830867867dadb13c6"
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
        "Harvested/verified timestamp recorded: 2026-12-26T12:30:44.551Z"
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
  "auth_token": "d74b686537f35cb43cb2e833913ca0c24b7cdcf991aa7781ea01569eb69b6cea"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
