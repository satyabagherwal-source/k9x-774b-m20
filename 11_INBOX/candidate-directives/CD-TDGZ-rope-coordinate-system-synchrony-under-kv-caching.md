# Candidate Directive: [CD-TDGZ] RoPE Coordinate System Synchrony Under KV Caching

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-2-7b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T13:40:56.606Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-2-7b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-2-7b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T13:40:56.606Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-2-7b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When computing RoPE frequencies for dynamic decoding, position IDs MUST be indexed according to the absolute sequence offset (i.e., `cache_position = past_seen_tokens + current_step`), NOT the local tensor dimension length of the incoming query chunk.

**WHY**:
During multi-token generation (e.g., speculative decoding or chunked prefill), query sequence length $S_{\text{query}}$ can be $> 1$ while total sequence length is $S_{\text{total}} = S_{\text{past}} + S_{\text{query}}$. If rotary position IDs are derived from `torch.arange(q.shape[-2])`, the tokens receive relative position offsets starting at 0 instead of their true context location $S_{\text{past}}$. This scrambles phase angles in the complex plane, corrupting the attention key-query dot product and destroying associative recall.

**WHEN TO APPLY**:
Every autoregressive generation loop, KV caching layer, speculative verification step, and chunked prefill engine.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

def compute_rope_embeddings(
    x: torch.Tensor,              # [B, H, S_curr, D]
    past_length: int,             # Total tokens currently in KV cache
    inv_freq: torch.Tensor,       # [D // 2]
    device: torch.device
) -> tuple[torch.Tensor, torch.Tensor]:
    seq_len = x.shape[-2]
    # Invariant: Generate absolute position IDs shifted by past_length
    positions = torch.arange(
        past_length, past_length + seq_len, dtype=torch.long, device=device
    )
    # Outer product for frequency matrix: [seq_len, D // 2]
    freqs = torch.outer(positions.float(), inv_freq)
    
    # Form 2D rotation representation: [1, 1, seq_len, D]
    emb = torch.cat((freqs, freqs), dim=-1)
    cos = emb.cos()[None, None, :, :]
    sin = emb.sin()[None, None, :, :]
    return cos.to(x.dtype), sin.to(x.dtype)

def rotate_half(x: torch.Tensor) -> torch.Tensor:
    x1 = x[..., : x.shape[-1] // 2]
    x2 = x[..., x.shape[-1] // 2 :]
    return torch.cat((-x2, x1), dim=-1)

def apply_rotary_pos_emb(q: torch.Tensor, k: torch.Tensor, cos: torch.Tensor, sin: torch.Tensor):
    q_embed = (q * cos) + (rotate_half(q) * sin)
    k_embed = (k * cos) + (rotate_half(k) * sin)
    return q_embed, k_embed
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER use local tensor sequence length for position IDs in caching loops
def unsafe_rope_compute(q, k, inv_freq):
    # CRITICAL BUG: When generating token 100, shape is [B, H, 1, D]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T13:40:56.819Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797687656819",
    "title": "RoPE Coordinate System Synchrony Under KV Caching",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-2-7b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "84f58e1e1be5cbc039ca2c101914656c54f681afacaa01bf7f8afbeb4db9814a"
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
        "Harvested/verified timestamp recorded: 2026-12-19T13:40:56.819Z"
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
  "auth_token": "4ad1d1817f4a6289a3531cfc2a410680d060ef28aa51a29d18c2c9201766f320"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
