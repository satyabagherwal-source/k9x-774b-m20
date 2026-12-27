# Candidate Directive: [CD-UNUF] Rotary Position Embedding (RoPE) Inverse Frequency Calculation Stability

<!-- PROVENANCE_START
{
  "source_repository": "hf-nomic-ai-nomic-embed-text-v1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T12:59:19.274Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nomic-ai-nomic-embed-text-v1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nomic-ai-nomic-embed-text-v1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T12:59:19.274Z`  
> **Learning ID**: `LEARN-EVO-hf-nomic-ai-nomic-embed-text-v1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing custom RoPE implementations for extended context windows (e.g., 8,192 tokens), `inv_freq` **MUST** be computed using double-precision float (`torch.float32` or `torch.float64`) prior to downcasting to the target execution dtype (e.g., `torch.bfloat16` or `torch.float16`). Furthermore, rotary positions **MUST** support dynamic broadcasting across arbitrary batch and head configurations without sequence unrolling.

**WHY**:
In long-sequence RoPE calculations where sequence length reaches $8,192$ and base frequency ($\theta$) is set to $1000.0$ or higher, computing:
$$\text{inv\_freq}_i = \frac{1}{\text{base}^{2i / d}}$$
directly in half-precision (`float16`) leads to severe underflow in higher head dimension indices ($i \approx d/2$). This causes adjacent token rotations to collapse to identical angles, creating high-frequency positional alias collisions and rendering the self-attention layer incapable of resolving absolute or relative token order at long context bounds.

**WHEN TO APPLY**:
Any transformer encoder or decoder incorporating Rotary Position Embeddings (RoPE), SuRE, or xPos, especially when operating over non-standard base theta values ($\theta \ne 10000.0$) and head dimensions $d \ge 64$.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class RotaryEmbedding(torch.nn.Module):
    def __init__(self, dim: int, max_position_embeddings: int = 8192, base: float = 1000.0):
        super().__init__()
        self.dim = dim
        self.max_position_embeddings = max_position_embeddings
        self.base = base
        
        # INVARIANT: Compute inv_freq strictly in float32 to prevent exponent collapse
        indices = torch.arange(0, self.dim, 2, dtype=torch.float32)
        inv_freq = 1.0 / (self.base ** (indices / self.dim))
        self.register_buffer("inv_freq", inv_freq, persistent=False)
        
        # Precompute cache up to max_position_embeddings
        self._set_cos_sin_cache(seq_len=max_position_embeddings, device=inv_freq.device, dtype=torch.float32)

    def _set_cos_sin_cache(self, seq_len: int, device: torch.device, dtype: torch.dtype):
        self.max_seq_len_cached = seq_len
        t = torch.arange(self.max_seq_len_cached, device=device, dtype=torch.float32)
        
        # Outer product: [seq_len, dim // 2]
        freqs = torch.outer(t, self.inv_freq)
        
        # Concatenate for full head dimension: [seq_len, dim]
        emb = torch.cat((freqs, freqs), dim=-1)
        self.register_buffer("cos_cached", emb.cos().to(dtype), persistent=False)
        self.register_buffer("sin_cached", emb.sin().to(dtype), persistent=False)

    def forward(self, x: torch.Tensor, seq_len: int):
        # x: [batch, heads, seq_len, head_dim]
        if seq_len > self.max_seq_len_cached:
            self._set_cos_sin_cache(seq_len=seq_len, device=x.device, dtype=x.dtype)
        return (
            self.cos_cached[:seq_len, :].to(dtype=x.dtype),
            self.sin_cached[:seq_len, :].to(dtype=x.dtype)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T12:59:19.478Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798376359478",
    "title": "Rotary Position Embedding (RoPE) Inverse Frequency Calculation Stability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nomic-ai-nomic-embed-text-v1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e69f4e8c7e4072b5e9f2d3c5e155048ad6a54048028b38fd0b4cfa8913e24345"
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
        "Harvested/verified timestamp recorded: 2026-12-27T12:59:19.478Z"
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
  "auth_token": "640212fe3e7752efcfc42b35e0bd4a3ae2b618c9101ceb781f21c43fe3cb4ed8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
