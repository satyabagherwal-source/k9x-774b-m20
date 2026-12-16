# Candidate Directive: [CD-TXTR] High-Base RoPE Frequency Precision Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-nanbeige-nanbeige4.3-33b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:26:23.298Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nanbeige-nanbeige4.3-33b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:26:23.298Z`  
> **Learning ID**: `LEARN-EVO-hf-nanbeige-nanbeige4.3-33b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When initializing Rotary Positional Embeddings with $\theta \ge 10^6$ over extended sequence contexts ($\text{seq\_len} \ge 65,536$), computation of inverse frequencies ($\text{inv\_freq}$) and rotary phases MUST be explicitly performed in `float32` or `float64` precision before casting to the target parameter tensor precision (`bfloat16`/`float16`). Under no circumstances may inverse frequencies be derived directly in half-precision.

**WHY**:
At $\theta = 120,000,000$ and $d = 128$, the lowest frequency components calculate as:
$$\text{inv\_freq}_i = \theta^{-2i / d} \quad \text{for } i = 63 \implies \theta^{-126/128} \approx (1.2 \times 10^8)^{-0.984375} \approx 1.097 \times 10^{-8}$$
In IEEE 754 `bfloat16`, the minimum non-zero positive subnormal value is $\approx 9.18 \times 10^{-41}$, but the machine epsilon for normal representation is $2^{-7} \approx 7.81 \times 10^{-3}$. When computing cumulative phases $\text{phase} = \text{pos} \times \text{inv\_freq}$ where $\text{pos} \in [0, 524288]$, multiplying a subnormal or low-precision inverse frequency yields zero or extreme rounding error, causing position collapse where tokens beyond sequence position 32,768 lose distinct positional representations and catastrophic attention collapse occurs.

**WHEN TO APPLY**:
Any LLM initialization, inference runtime (vLLM, TensorRT-LLM, Hugging Face Transformers), or custom FlashAttention wrapper where RoPE $\theta > 10^6$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class HighPrecisionRoPE(nn.Module):
    def __init__(self, dim: int, max_position_embeddings: int = 524288, base: float = 120000000.0):
        super().__init__()
        self.dim = dim
        self.max_seq_len_cached = max_position_embeddings
        self.base = base
        
        # Enforce float32 accumulation for inv_freq computation
        inv_freq = 1.0 / (
            torch.tensor(self.base, dtype=torch.float32) ** (
                torch.arange(0, self.dim, 2, dtype=torch.float32) / self.dim
            )
        )
        self.register_buffer("inv_freq", inv_freq, persistent=False)
        self._set_cos_sin_cache(
            seq_len=max_position_embeddings, 
            device=self.inv_freq.device, 
            dtype=torch.bfloat16
        )

    def _set_cos_sin_cache(self, seq_len: int, device: torch.device, dtype: torch.dtype):
        self.max_seq_len_cached = seq_len
        # Positions generated in float32 to prevent rounding error at pos > 65536
        t = torch.arange(self.max_seq_len_cached, device=device, dtype=torch.float32)
        
        # Outer product in float32
        freqs = torch.outer(t, self.inv_freq.to(torch.float32))
        
        # Concatenate along the last dimension for 2D rotation
        emb = torch.cat((freqs, freqs), dim=-1)
        
        # Cast to target tensor dtype (e.g., bfloat16) ONLY after full trig calculation
        self.register_buffer("cos_cached", emb.cos().to(dtype), persistent=False)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:26:23.485Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797423983485",
    "title": "High-Base RoPE Frequency Precision Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nanbeige-nanbeige4.3-33b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "d14984e6fcd668f8815903d14d49ed46ad354ed1c6e1a5851dcdb62dc172a2a3"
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:26:23.486Z"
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
  "auth_token": "a5eeb5c4fcd053a2c1f96aae4c694a923c77a0692b3b4d50e3bf7ed2869f5228"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
