# Candidate Directive: [CD-OYI7] Multi-Token Prediction (MTP) Speculative Execution Guard

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-qwen3.8-27b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-10T05:40:34.959Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-qwen3.8-27b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-10T05:40:34.959Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-qwen3.8-27b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running inference on architectures containing Multi-Token Prediction heads (`mtp_num_hidden_layers > 0`), the inference engine **MUST** implement strict output validation against the primary head logits and **MUST NOT** accept speculative tokens from MTP heads unless the draft verification satisfies the condition:
$$P_{\text{primary}}(x_{t+k} \mid x_{<t+k}) \ge \tau \cdot \max_{w} P_{\text{primary}}(w \mid x_{<t+k})$$
where $\tau$ is the acceptance threshold ($0 < \tau \le 1$). If the verification fails, the engine **MUST** purge the speculative KV-cache entries and roll back state to token step $t+1$.

**WHY**:
MTP heads parallelize token generation by predicting $k$ future tokens ahead. In hybrid models, linear attention state states carry recurrent dependencies. Committing unverified tokens into recurrent memory corrupts the rolling SSM hidden state vector $h_t$. Once corrupted, the recurrent state cannot be fixed simply by rolling back an index counter; it requires rebuilding the internal SSM state from the checkpointed full-attention boundary.

**WHEN TO APPLY**:
Engines serving models with auxiliary prediction heads (`mtp_num_hidden_layers >= 1`) interacting with stateful or recurrent attention mechanisms.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import torch

class MTPSpeculativeVerifier:
    def __init__(self, acceptance_threshold: float = 0.85):
        self.threshold = acceptance_threshold

    @torch.inference_mode()
    def verify_and_commit_state(
        self,
        primary_logits: torch.Tensor,
        speculative_tokens: torch.Tensor,
        ssm_state_cache: torch.Tensor
    ) -> tuple[torch.Tensor, torch.Tensor]:
        """
        Validates MTP generated tokens before allowing mutation of linear-attention recurrent state.
        """
        probs = torch.softmax(primary_logits, dim=-1)
        accepted_tokens = []
        # Clone recurrent state snapshot prior to speculative mutation
        checkpointed_state = ssm_state_cache.clone()

        for idx, draft_token in enumerate(speculative_tokens):
            max_prob, argmax_token = torch.max(probs[idx], dim=-1)
            draft_prob = probs[idx, draft_token]

            # Invariant: If draft token falls below relative threshold, reject cascade
            if draft_prob < (self.threshold * max_prob):
                # Rollback recurrent SSM cache to clean checkpoint
                return torch.tensor(accepted_tokens, dtype=torch.long), checkpointed_state
            
            accepted_tokens.append(draft_token.item())

        return torch.tensor(accepted_tokens, dtype=torch.long), ssm_state_cache
```

**NEGATIVE CONSTRAINT**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T05:40:35.118Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796881235118",
    "title": "Multi-Token Prediction (MTP) Speculative Execution Guard",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-qwen3.8-27b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "976fc19e788f0e194b245842b68063d3c81b78a380344fac929b005868fe2eaf"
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-10T05:40:35.118Z"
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
  "auth_token": "648feba2359a2439b4ed92aea48bfe74f78f9ef35df080d86b78757ad80269a6"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
