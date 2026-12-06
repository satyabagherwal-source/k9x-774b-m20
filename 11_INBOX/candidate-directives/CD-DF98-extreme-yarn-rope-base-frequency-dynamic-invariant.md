# Candidate Directive: [CD-DF98] Extreme YaRN RoPE Base Frequency Dynamic Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T11:28:50.901Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T11:28:50.901Z`  
> **Learning ID**: `LEARN-EVO-hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding rotary positional embedding (RoPE) context horizons from base lengths ($L_{\text{orig}} \le 65,536$) to ultra-long horizons ($L_{\text{target}} \ge 1,048,576$), configurations MUST scale the rotary base theta dynamically ($\theta_{\text{base}} \ge 100,000$ for intermediate layers, $\beta_{\text{fast}} = 32$, $\beta_{\text{slow}} = 1$) and MUST NOT apply uniform linear interpolation across all frequency bands.

**WHY**:
Linear frequency interpolation destroys high-frequency rotary dimensions responsible for immediate token-to-token syntactic dependencies (local grammar, code punctuation, pointer references), causing prompt corruption. YaRN (Yet another RoPE extensioN) partitions rotary frequencies into three bands: high-frequency (untouched, no interpolation), medium-frequency (smooth ramp interpolation between $\beta_{\text{slow}}$ and $\beta_{\text{fast}}$), and low-frequency (fully interpolated by factor $S$). DeepSeek-V4.1 combines this with layer-specific compression thetas (`compress_rope_theta: 160000`), guaranteeing attention score resolution across 1M context boundaries without perplexity explosion.

**WHEN TO APPLY**:
Context window extensions exceeding $4\times$ the original training limit.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import math
import torch

def compute_yarn_rotary_frequencies(
    dim: int,
    original_max_pos: int = 65536,
    target_max_pos: int = 1048576,
    base_theta: float = 10000.0,
    beta_fast: float = 32.0,
    beta_slow: float = 1.0,
    factor: float = 16.0,
    device: torch.device = torch.device('cpu')
) -> torch.Tensor:
    """
    Calculates YaRN-scaled inverse frequencies satisfying the 1M-token boundary.
    """
    pos_freqs = torch.arange(0, dim, 2, dtype=torch.float32, device=device)
    inv_freq = 1.0 / (base_theta ** (pos_freqs / dim))
    
    low_idx = 0
    high_idx = dim // 2
    
    # Boundary thresholds based on wavelength ratios
    # Wavelength lambda = 2 * pi / inv_freq
    wavelengths = 2.0 * math.pi / inv_freq
    
    # Calculate ramp boundaries
    scaled_inv_freq = inv_freq / factor
    
    # Frequency interpolation ramp
    ramp = torch.clamp((wavelengths - (original_max_pos / beta_fast)) / 
                       ((original_max_pos / beta_slow) - (original_max_pos / beta_fast) + 1e-8), 
                       min=0.0, max=1.0)
    
    # Blend unscaled frequencies with scaled frequencies
    final_inv_freq = (1.0 - ramp) * inv_freq + ramp * scaled_inv_freq
    return final_inv_freq
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T11:28:51.067Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796556531067",
    "title": "Extreme YaRN RoPE Base Frequency Dynamic Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-deepseek-ai-deepseek-v4.1-flash-1017-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "1a546d3ba8f3375526ab845e2d6328b88adc2d40b62a566326423b669755247f"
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
        "Harvested/verified timestamp recorded: 2026-12-06T11:28:51.067Z"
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
  "auth_token": "d966a977ed681ebbd15d9e1b3ddc6baea74f6d4c91a563e088cec2d7b44a1999"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
