# Candidate Directive: [CD-3MAV] High-Precision Preservation Invariant for Latent Router Gates

<!-- PROVENANCE_START
{
  "source_repository": "hf-edge0-edge0-145b-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T11:17:53.053Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-edge0-edge0-145b-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-edge0-edge0-145b-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T11:17:53.053Z`  
> **Learning ID**: `LEARN-EVO-hf-edge0-edge0-145b-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
In MoE architectures executing with sub-8-bit expert weights, the dynamic routing network (including down-projections, gating logits calculation, and softmax normalization) MUST execute in a minimum precision of BF16/FP16, and routing dispatch tables MUST be materialized in deterministic 32-bit integer indices prior to kernel launching. Router weights MUST NOT be quantized below FP8.

**WHY**:
Sub-8-bit quantization on MoE router networks introduces jitter in token-to-expert assignment. When top-$k$ routing margins are small ($\Delta \text{logit} < 0.05$), low-precision noise flips expert assignments across adjacent inference steps. This invalidates continuous KV-cache prefetching, induces expert imbalance cascades, and causes severe multi-turn agentic task failures where token continuity is mandatory.

**WHEN TO APPLY**:
Every MoE routing, gating, and dispatch gate layer in production architectures.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class LatentMoERouter(nn.Module):
    def __init__(self, d_model: int, d_latent: int, num_experts: int, top_k: int):
        super().__init__()
        self.d_model = d_model
        self.d_latent = d_latent
        self.num_experts = num_experts
        self.top_k = top_k
        
        # Router projection layers must be pinned in BF16
        self.proj_down = nn.Linear(d_model, d_latent, bias=False, dtype=torch.bfloat16)
        self.gate_proj = nn.Linear(d_latent, num_experts, bias=False, dtype=torch.bfloat16)
        
    def forward(self, hidden_states: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        # Enforce high-precision contract at runtime
        orig_dtype = hidden_states.dtype
        x = hidden_states.to(torch.bfloat16)
        
        # Latent projection: preserves representation manifold without quantization noise
        latent = self.proj_down(x)
        logits = self.gate_proj(latent) # [B, S, num_experts]
        
        # Top-k selection in FP32 to prevent numerical underflow/ties
        probs = F.softmax(logits.to(torch.float32), dim=-1)
        topk_weights, topk_indices = torch.topk(probs, self.top_k, dim=-1)
        
        # Normalize top-k weights
        topk_weights = topk_weights / (topk_weights.sum(dim=-1, keepdim=True) + 1e-9)
        
        # Dispatch indices returned strictly as int32/int64
        return topk_weights.to(orig_dtype), topk_indices.to(torch.int32)
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T11:17:53.190Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796383073190",
    "title": "High-Precision Preservation Invariant for Latent Router Gates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-edge0-edge0-145b-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "0db97f196a9240ff768cc479e0d2283bf1a9c33705775769a0762eef6d0b7696"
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
        "Harvested/verified timestamp recorded: 2026-12-04T11:17:53.190Z"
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
  "auth_token": "58f83783af2b41097dbd78b09dc4bfa2bb530fbdf76a86bad57e65826ac08f5e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
