# Candidate Directive: [CD-8EXF] Sinkhorn-Balanced Expert Parallel Router Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-11T09:27:20.051Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-11T09:27:20.051Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**: When implementing distributed Mixture-of-Experts with All-to-All communication (`torch_a2a_router`) across high-latency or PCIe/inter-node network boundaries (e.g., ConnectX-7 link on desktop GB10 clusters), the routing gate MUST enforce an iterative Sinkhorn-Knopp normalization loop with an explicit epsilon stabilizer ($10^{-6}$) and fixed iteration cap ($20$) before applying top-$k$ masking. Raw softmax gating MUST NOT be used across distributed non-NVLink boundaries.

**WHY**: Raw top-$k$ softmax gating induces acute token-to-expert load imbalance under non-uniform token distributions. In distributed expert parallel deployments with limited bandwidth, an overloaded expert on Node 1 forces Node 0 to stall waiting on NCCL/P2P point-to-point transfers (`torch_a2a_experts`), converting an $O(1)$ routing step into a catastrophic straggler bottleneck where GPU utilization drops below 30% and NCCL communication timeouts trigger engine panics. Sinkhorn balancing guarantees near-uniform expert allocation bounds.

**WHEN TO APPLY**: Any distributed MoE serving environment where the interconnect bandwidth is bounded below NVLink intra-chassis rates (e.g., dual-node clusters over RoCEv2/Infiniband ConnectX-7, PCIe switches) and expert routing utilizes all-to-all collectives.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn as nn
import torch.nn.functional as F

class SinkhornBalancedMoERouter(nn.Module):
    def __init__(
        self,
        hidden_size: int,
        num_experts: int = 224,
        top_k: int = 8,
        hc_sinkhorn_iters: int = 20,
        hc_eps: float = 1e-6,
        hc_mult: float = 4.0,
    ) -> None:
        super().__init__()
        self.num_experts = num_experts
        self.top_k = top_k
        self.sinkhorn_iters = hc_sinkhorn_iters
        self.eps = hc_eps
        self.mult = hc_mult
        self.gate_proj = nn.Linear(hidden_size, num_experts, bias=False)

    def forward(self, hidden_states: torch.Tensor) -> tuple[torch.Tensor, torch.Tensor]:
        # hidden_states: [batch_size * seq_len, hidden_size]
        logits = self.gate_proj(hidden_states)  # [N, num_experts]
        
        # Guard against zero-variance / uninitialized activations
        logits = logits * self.mult
        
        # SINKHORN-KNOPP EQUALIZATION LOOP
        # Balance tokens across experts to prevent all-to-all buffer saturation
        with torch.no_grad():
            Q = torch.exp(logits - torch.max(logits, dim=-1, keepdim=True).values)
            # Invariant: Q has shape [N, E]
            N, E = Q.shape
            r = torch.ones((N, 1), device=Q.device, dtype=Q.dtype) / N
            c = torch.ones((1, E), device=Q.device, dtype=Q.dtype) / E

            for _ in range(self.sinkhorn_iters):
                u = r / (torch.matmul(Q, torch.ones((E, 1), device=Q.device, dtype=Q.dtype)) + self.eps)
                Q = u * Q

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-11T09:27:20.208Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796981240207",
    "title": "Sinkhorn-Balanced Expert Parallel Router Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-glm5.3-flash-e224-dgx-spark-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ca6f58ffa681d3effc9e7bc7aabf1c295fdc9c7ac82c985db63c1939a3ca9229"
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
        "Harvested/verified timestamp recorded: 2026-12-11T09:27:20.208Z"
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
  "auth_token": "06d9669cf1c30d923703a813ab3ce2ac9e5fc9245de82f78fa23ca2a0dc6a5c8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
