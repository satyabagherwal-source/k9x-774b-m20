# Candidate Directive: [CD-K10G] Multi-Head Latent Attention (MLA) Matrix Absorption Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T09:29:27.174Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-xingchen-agi-xing4.1-preview-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T09:29:27.174Z`  
> **Learning ID**: `LEARN-EVO-hf-xingchen-agi-xing4.1-preview-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
During the autoregressive decode phase of Multi-Head Latent Attention (MLA), the model runtime MUST absorb the projection matrix $W_{uk}$ (decompression from latent dimension $d_c$ to head keys) directly into the query projection weights $W_{q}$ ahead of the generation loop:
$$W_{q\_absorbed} = W_q \cdot W_{uk}^T$$
The runtime MUST NOT dynamically decompress the compressed KV cache ($c_{kv}$) into uncompressed key matrices per token per layer during single-query autoregressive steps.

**WHY**:
Decompressing $c_{kv} \in \mathbb{R}^{B \times 1 \times d_c}$ into $K \in \mathbb{R}^{B \times S \times N_{heads} \times d_{head}}$ for all past cached tokens at every step transforms an $O(B \cdot S \cdot d_c)$ memory bandwidth bound operation into an $O(B \cdot S \cdot N_{heads} \cdot d_{head})$ bandwidth explosion. For Xing4.1-Preview ($d_c = 512$, $N_{heads} = 128$, $d_{head} = 128$), decompression inflates memory bandwidth demand from $512$ bytes/token to $16,384$ bytes/token (a 32x bandwidth regression), saturating memory buses and rendering 1M-token context decoding computationally intractable.

**WHEN TO APPLY**:
Any implementation of DeepSeek-V2, DeepSeek-V3, or Xing4.1-Preview MLA decoding in PyTorch, Triton, CUDA, or C++ inference kernels.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class MLADecodingAbsorber:
    """
    Enforces MLA Key-Cache Absorption:
    Decodes directly against latent KV cache c_kv without expanding past keys.
    """
    def __init__(self, w_q_nope: torch.Tensor, w_uk: torch.Tensor):
        """
        w_q_nope: Shape (num_heads * qk_nope_head_dim, q_lora_rank)
        w_uk:     Shape (num_heads * qk_nope_head_dim, kv_lora_rank)
        """
        self.num_heads = 128
        self.nope_dim = 128
        self.kv_lora_rank = 512
        
        # Reshape w_uk to (num_heads, nope_dim, kv_lora_rank)
        w_uk_reshaped = w_uk.view(self.num_heads, self.nope_dim, self.kv_lora_rank)
        w_q_reshaped = w_q_nope.view(self.num_heads, self.nope_dim, -1)
        
        # Pre-absorb: compute fused query projection matrix
        # Absorbed projection directly maps latent key c_kv to attention score space
        self.w_uk_reshaped = w_uk_reshaped # Cached for batch computation
        
    def compute_attention_scores_absorbed(
        self,
        q_nope: torch.Tensor,          # (batch, num_heads, 1, nope_dim)
        latent_kv_cache: torch.Tensor  # (batch, seq_len, kv_lora_rank)
    ) -> torch.Tensor:
        """
        q_nope: single step new token query
        latent_kv_cache: past token history stored strictly as 512-dim vectors
        """
        # Instead of projecting latent_kv_cache -> K_nope (seq_len * 16384),
        # project current single query q_nope -> q_latent (1 * 512):
        # q_latent = q_nope * w_uk

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T09:29:27.328Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798795767328",
    "title": "Multi-Head Latent Attention (MLA) Matrix Absorption Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-xingchen-agi-xing4.1-preview-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "f92075638bf6296baa3c295180aa0eccedf30ebf387344c0b187916aaa2a81ae"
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
        "Harvested/verified timestamp recorded: 2027-01-01T09:29:27.328Z"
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
  "auth_token": "ff5a01b0260be92d4e247fc01d14026a1ec2ba7dc34da5eebcbf764f5ac9e218"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
