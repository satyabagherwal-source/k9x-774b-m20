# Candidate Directive: [CD-KM2E] RoPE High-Base Invariant Phase Shift Calibration

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen3-14b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:11.274Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen3-14b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen3-14b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:11.274Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen3-14b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing Rotary Position Embeddings (RoPE) with high base values ($\theta \ge 1,000,000$), position embedding frequency computation MUST be executed in Float32 or Float64 precision prior to casting to the model execution dtype (BFloat16/Float16). Systems MUST NOT compute inverse frequencies directly within reduced-precision float formats.

**WHY**:
With $\theta = 1,000,000$ and $dim = 128$, the smallest inverse frequency index is calculated as $\theta^{-2(d-1)/D} = 1000000^{-126/128} \approx 10^{-6} \times 1.15$. In IEEE 754 BFloat16 (which has only 7 bits of mantissa), values approaching $10^{-6}$ experience severe exponent underflow and catastrophic precision truncation to $0.0$, zeroing out the high-frequency positional rotations on the upper half of the head dimensions and causing immediate attention entropy collapse at long sequence positions ($L > 4096$).

**WHEN TO APPLY**:
All custom positional embedding modules, weight loaders, and custom RoPE kernels in PyTorch, JAX, or C++/CUDA.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def compute_rope_inverse_frequencies(
    dim: int, 
    rope_theta: float = 1000000.0, 
    device: torch.device = torch.device("cpu")
) -> torch.Tensor:
    """
    Computes RoPE frequencies strictly in float32 precision to prevent
    mantissa underflow on high-base configurations.
    """
    # MUST compute indices in float32/float64
    indices = torch.arange(0, dim, 2, dtype=torch.float32, device=device)
    
    # Compute inverse frequency exponents
    inv_freq = 1.0 / (rope_theta ** (indices / dim))
    
    # Return as float32; casting to bf16 occurs ONLY during runtime rotation application
    return inv_freq
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Direct calculation in low-precision floating point
def bad_rope_freqs(dim: int, rope_theta: float = 1000000.0):
    # Underflows mantissa; values round to 0.0 or incur huge relative error
    indices = torch.arange(0, dim, 2, dtype=torch.bfloat16)
    inv_freq = 1.0 / (torch.tensor(rope_theta, dtype=torch.bfloat16) ** (indices / dim))
    return inv_freq
```

**VERIFICATION METHOD**:
Verify that the lowest calculated inverse frequency maintains non-zero precision:
```python
def test_rope_underflow():
    inv_freq = compute_rope_inverse_frequencies(128, 1000000.0)
    assert inv_freq[-1].item() > 0.0
    assert not torch.isnan(inv_freq).any()

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:11.414Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410111414",
    "title": "RoPE High-Base Invariant Phase Shift Calibration",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen3-14b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "014dd9f5a1c3383b732b8f2a1527575b747a7f0c16c7212ffba8fc54ee452251"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:11.414Z"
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
  "auth_token": "43578177cf81cd5c379d7a3334b817e4253a60470add11bc267199cc09a2c6e7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
