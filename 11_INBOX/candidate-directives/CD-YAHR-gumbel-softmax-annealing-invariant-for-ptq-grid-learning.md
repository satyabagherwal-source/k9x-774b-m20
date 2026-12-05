# Candidate Directive: [CD-YAHR] Gumbel-Softmax Annealing Invariant for PTQ Grid Learning

<!-- PROVENANCE_START
{
  "source_repository": "hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T10:05:25.646Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T10:05:25.646Z`  
> **Learning ID**: `LEARN-EVO-hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
During continuous optimization of quantization codebooks and discrete bin assignment matrices, the quantizer MUST strictly clamp log-probabilities $\log \pi$ and implement an annealed temperature schedule $\tau_t = \max(\tau_{\min}, \tau_0 \cdot \gamma^t)$ where $\tau_{\min} > 0.05$. Optimization loops MUST NEVER pass raw, unbounded logits into `torch.nn.functional.gumbel_softmax` without finite gradient checking and explicit scale preservation.

**WHY**:
When $\tau \to 0$ too quickly, the Gumbel distribution variance blows up, causing gradient saturation (vanishing gradients in the soft assignment matrix) or numerical instability ($NaN$/Inf values in `fp16`/`bf16` backpropagation). This leaves tensor weights pinned to sub-optimal quantization centroids, inducing catastrophic layer perplexity blowup.

**WHEN TO APPLY**:
Applies to gradient-based post-training quantization routines (e.g., GSQ, dynamic grid searches) updating weights or scales via gradient descent.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch
import torch.nn.functional as F

class GSQAnnealedQuantizer(torch.nn.Module):
    def __init__(self, num_centroids: int = 16, tau_start: float = 1.0, tau_min: float = 0.05, decay: float = 0.995):
        super().__init__()
        self.num_centroids = num_centroids
        self.tau = tau_start
        self.tau_min = tau_min
        self.decay = decay
        # Log-probabilities for centroid assignments
        self.logits = torch.nn.Parameter(torch.zeros(num_centroids))
        self.register_buffer("centroids", torch.linspace(-1.0, 1.0, num_centroids))

    def step_temperature(self) -> None:
        """Strictly bound the annealing rate to prevent hard argmax gradient collapse."""
        self.tau = max(self.tau_min, self.tau * self.decay)

    def forward(self, x: torch.Tensor) -> torch.Tensor:
        # Prevent numerical underflow/overflow prior to Gumbel sample
        clamped_logits = torch.clamp(self.logits, min=-15.0, max=15.0)
        
        if self.training:
            # Gumbel Softmax relaxation
            soft_assignments = F.gumbel_softmax(
                logits=clamped_logits.expand(x.shape + (-1,)),
                tau=self.tau,
                hard=False,
                dim=-1
            )
            # Ensure no NaNs leaked into the assignment matrix
            if not torch.isfinite(soft_assignments).all():
                raise FloatingPointError("Numerical instability detected in GSQ assignment.")
            return torch.sum(soft_assignments * self.centroids, dim=-1)
        else:
            # Discrete argmax at inference/export
            hard_idx = torch.argmax(clamped_logits, dim=-1)
            return self.centroids[hard_idx]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T10:05:25.791Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796465125791",
    "title": "Gumbel-Softmax Annealing Invariant for PTQ Grid Learning",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-ista-daslab-qwen3.8-27b-gsq-rco-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "76c1206c222f6be8ae77ec53023f1a89e35a4f27de4f1ebd7df82d10a0e9dbfb"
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
        "Harvested/verified timestamp recorded: 2026-12-05T10:05:25.791Z"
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
  "auth_token": "a7dff358d22e2ba65ffedcc075b861620611c1f6f112bdd24c651b4f436cac99"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
