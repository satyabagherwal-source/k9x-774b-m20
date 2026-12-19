# Candidate Directive: [CD-4AJE] High-Base Frequency Rotary Embedding Scaling (RoPE Theta Invariant)

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T08:13:30.617Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T08:13:30.617Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When scaling the context window of rotary position-encoded transformer architectures beyond 4,096 tokens, implementations MUST scale the base frequency parameter $\theta$ (RoPE base) upward proportionally to the context expansion factor (specifically $\theta \ge 500,000.0$ for context lengths $\ge 8,192$), and MUST NOT rely on linear position index interpolation alone without frequency base expansion.

**WHY**:
Standard $\theta = 10,000$ values cause positional rotation vectors for the upper token indices to experience rapid phase collision and gradient collapse in the attention matrix $\mathbf{Q}\mathbf{K}^T$. The dot products of high-frequency dimensions decay too rapidly, while low-frequency dimensions lack the resolution to distinguish relative distances beyond $4,096$ tokens, leading to catastrophic context forgetting and needle-in-a-haystack retrieval failure.

**WHEN TO APPLY**:
Applies to all RoPE implementations (GQA, MHA, MQA) in autoregressive models handling context lengths $\ge 8,192$ during pretraining or RoPE fine-tuning extensions.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def precompute_rope_freqs_cis(
    dim: int, 
    end: int, 
    theta: float = 500000.0
) -> torch.Tensor:
    """
    Computes precomputed complex RoPE frequencies with high-theta baseline.
    dim: head_dim (e.g., 128)
    end: max_seq_len (e.g., 8192)
    theta: frequency base (500000.0 for Llama 3)
    """
    # Verify invariant: head dimension must be even for 2D rotation grouping
    assert dim % 2 == 0, f"Head dimension {dim} must be divisible by 2"
    
    # Compute inverse frequencies strictly in float32 to prevent underflow
    freqs = 1.0 / (theta ** (torch.arange(0, dim, 2)[: (dim // 2)].float() / dim))
    t = torch.arange(end, device=freqs.device, dtype=torch.float32)
    
    # Outer product for time-frequency grid
    freqs = torch.outer(t, freqs)
    
    # Convert to unit complex numbers on the unit circle
    freqs_cis = torch.polar(torch.ones_like(freqs), freqs)
    return freqs_cis  # Shape: [max_seq_len, dim // 2]
```

**NEGATIVE CONSTRAINT**:
```python
# DO NOT USE: Legacy low-theta setting across long context windows (>4k)
def bad_precompute_freqs(dim: int, end: int):
    # CRITICAL BUG: theta=10000.0 leads to attention saturation 
    # and severe performance degradation beyond 4096 positions
    theta = 10000.0
    freqs = 1.0 / (theta ** (torch.arange(0, dim, 2).float() / dim))
    t = torch.arange(end)
    return torch.outer(t, freqs) # Missing complex unit polarization and stability bounds

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T08:13:30.840Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797668010840",
    "title": "High-Base Frequency Rotary Embedding Scaling (RoPE Theta Invariant)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e0d54bd6423daf15d007c8ff28cfaa66227a5b0a670d67a7f0718d6431323b4a"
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
        "Harvested/verified timestamp recorded: 2026-12-19T08:13:30.841Z"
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
  "auth_token": "25631f8e6dbc6ebb3d572e9996ca4ef35391cccc95a49915689e56f1d51ba160"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
