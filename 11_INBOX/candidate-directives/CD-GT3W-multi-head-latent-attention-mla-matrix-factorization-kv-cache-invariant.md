# Candidate Directive: [CD-GT3W] Multi-Head Latent Attention (MLA) Matrix Factorization & KV Cache Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meituan-longcat-longcat-2.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T12:27:14.182Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meituan-longcat-longcat-2.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T12:27:14.182Z`  
> **Learning ID**: `LEARN-EVO-hf-meituan-longcat-longcat-2.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Systems implementing Multi-Head Latent Attention (MLA) MUST store only the compressed latent Key-Value vector ($c_t^{KV}$) and the decoupled Key RoPE component ($k_t^R$) in the persistent autoregressive KV cache. Decoupled value states ($v$) and non-RoPE key states ($k_{nope}$) MUST NOT be cached independently; they MUST be re-projected on-the-fly or folded directly into the projection matrices during inference.

**WHY**:
Storing uncompressed keys and values across 64 attention heads with head dimension 128 consumes:
$$2 \times 64 \times 128 \times 2\text{ bytes} = 32,768\text{ bytes/token/layer}$$
Over a 524,288 token context across 38 layers, this requires 650 GB of VRAM per sequence, crashing server memory. Storing only the compressed latent dimension ($d_c = 512$) and RoPE component ($d_r = 64$) consumes:
$$(512 + 64) \times 2\text{ bytes} = 1,152\text{ bytes/token/layer}$$
This yields a $28.4\times$ KV cache reduction, allowing 512k context lengths to fit within standard accelerator memory.

**WHEN TO APPLY**:
In all transformer inference engines, serving runtimes, and training frameworks utilizing low-rank latent attention models (e.g., DeepSeek-V2/V3/LongCat architectures).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn

class MLAKVCacheEntry:
    def __init__(self, max_batch_size: int, max_seq_len: int, kv_lora_rank: int = 512, qk_rope_head_dim: int = 64, dtype=torch.bfloat16):
        # Only allocate memory for compressed KV latent + RoPE component
        self.k_rope_cache = torch.empty((max_batch_size, max_seq_len, qk_rope_head_dim), dtype=dtype)
        self.c_kv_cache = torch.empty((max_batch_size, max_seq_len, kv_lora_rank), dtype=dtype)
        self.current_len = 0

    def append(self, c_kv_t: torch.Tensor, k_rope_t: torch.Tensor):
        """
        c_kv_t: [B, 1, 512]
        k_rope_t: [B, 1, 64]
        """
        idx = self.current_len
        self.c_kv_cache[:, idx:idx+1, :] = c_kv_t
        self.k_rope_cache[:, idx:idx+1, :] = k_rope_t
        self.current_len += 1

    def get_past_kv(self):
        return (
            self.c_kv_cache[:, :self.current_len, :],
            self.k_rope_cache[:, :self.current_len, :]
        )
```

**NEGATIVE CONSTRAINT**:
```python
# NEVER decompress and cache the full uncompressed KV tensors in MLA decoders
class BrokenMLACache:
    def __init__(self, layers=38, heads=64, dim=128):
        # ANTI-PATTERN: Allocates full tensor KV cache, completely defeating MLA architecture
        # Consumes ~650GB VRAM at 512k sequence length

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T12:27:14.396Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798720034396",
    "title": "Multi-Head Latent Attention (MLA) Matrix Factorization & KV Cache Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meituan-longcat-longcat-2.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "8087d687692f96d6338db0f5b7f25a97c02b57d7f27ca8cd6fbcee4aab967c99"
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
        "Harvested/verified timestamp recorded: 2026-12-31T12:27:14.396Z"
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
  "auth_token": "aae33cb5b9f78e619bf61934ff3724780ec8d07f3223c140cb0be33420067df6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
