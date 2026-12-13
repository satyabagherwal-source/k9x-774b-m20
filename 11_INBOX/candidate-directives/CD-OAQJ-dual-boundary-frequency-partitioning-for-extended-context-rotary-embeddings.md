# Candidate Directive: [CD-OAQJ] Dual-Boundary Frequency Partitioning for Extended-Context Rotary Embeddings

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-13T09:15:01.942Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-3.1-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-13T09:15:01.942Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-3.1-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When scaling Rotary Position Embeddings (RoPE) beyond the base pretraining sequence length ($L > L_{\text{orig}}$), the system **MUST NOT** apply uniform linear interpolation across all frequency bands. The implementation **MUST** partition the inverse frequency vector into three distinct bands using two wavelength cutoffs ($\lambda_{\text{high}}$, $\lambda_{\text{low}}$):
1. Frequencies with wavelength $\lambda < \lambda_{\text{high}}$ **MUST** remain unscaled (scale factor = $1.0$).
2. Frequencies with wavelength $\lambda > \lambda_{\text{low}}$ **MUST** be scaled linearly by $\frac{L_{\text{orig}}}{L_{\text{target}}}$.
3. Intermediate frequencies ($\lambda_{\text{high}} \le \lambda \le \lambda_{\text{low}}$) **MUST** use smooth polynomial or harmonic interpolation between $1.0$ and $\frac{L_{\text{orig}}}{L_{\text{target}}}$.

**WHY**:
Applying uniform linear interpolation degrades high-frequency positional representations, destroying the model's ability to discriminate immediate adjacent token positions ($pos$ vs $pos+1$), which degrades grammar and token-level logic. Leaving all frequencies unscaled causes high-context tokens to rotate into overlapping, uncalibrated phase angles, resulting in catastrophic loss of coherence past $L_{\text{orig}}$.

**WHEN TO APPLY**:
Apply in any attention runtime implementing context extensions where $L_{\text{max}} > L_{\text{orig}}$ (e.g., Llama-3.1 RoPE parameterization where $L_{\text{orig}}=8192$, $L_{\text{target}}=131072$, $\theta=500,000$).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def calculate_llama31_rope_frequencies(
    dim: int,
    base: float = 500000.0,
    factor: float = 8.0,
    low_freq_factor: float = 1.0,
    high_freq_factor: float = 4.0,
    original_max_position_embeddings: int = 8192,
    device: torch.device = torch.device("cpu")
) -> torch.Tensor:
    """
    Computes Llama-3.1 frequency bands with smooth multi-frequency scaling.
    Guarantees exact numerical parity with native Meta/HuggingFace implementations.
    """
    assert dim % 2 == 0, f"Dimension must be even, got {dim}"
    
    # Exponent indices: [0, 2, 4, ..., dim - 2]
    idx = torch.arange(0, dim, 2, dtype=torch.float32, device=device)
    inv_freq = 1.0 / (base ** (idx / dim))
    
    # Calculate wavelengths: lambda = 2 * pi / inv_freq
    wavelengths = 2.0 * torch.pi / inv_freq
    
    low_freq_wavelen = original_max_position_embeddings / low_freq_factor
    high_freq_wavelen = original_max_position_embeddings / high_freq_factor
    
    # Smooth ramp calculation for intermediate frequencies
    # smooth = 0.0 -> no scaling (factor 1.0)
    # smooth = 1.0 -> full scaling (factor 1.0 / factor)
    smooth = (original_max_position_embeddings / wavelengths - low_freq_factor) / (
        high_freq_factor - low_freq_factor
    )
    smooth = torch.clamp(smooth, min=0.0, max=1.0)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T09:15:02.103Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797153302103",
    "title": "Dual-Boundary Frequency Partitioning for Extended-Context Rotary Embeddings",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-3.1-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "02db914526bcedc0d3e4b6a1e3612425e764e4d4a77f98cb9b3d1632b6e6f6d7"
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
        "Harvested/verified timestamp recorded: 2026-12-13T09:15:02.104Z"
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
  "auth_token": "9122f9f5268968f54d8f7734dceb1e3cd1a445ac1bcc5352c7e7143fb7d197ba"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
