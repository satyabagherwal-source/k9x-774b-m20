# Candidate Directive: [CD-O838] Multi-Token Prediction (MTP) Speculative Rollback State Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-unsloth-qwen3.8-flash-next-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-17T01:25:45.926Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-unsloth-qwen3.8-flash-next-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-unsloth-qwen3.8-flash-next-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-17T01:25:45.926Z`  
> **Learning ID**: `LEARN-EVO-hf-unsloth-qwen3.8-flash-next-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When running speculative decoding with auxiliary MTP (Multi-Token Prediction) heads, the runtime **MUST** enforce atomic sequence state synchronization. Specifically, if speculative token candidate $x_{t+k}$ fails verification against the primary model's sampled distribution, the key-value cache length ($KV_{\text{len}}$), rotary position embeddings ($pos$), and sequence generation buffers **MUST** be atomically rolled back to the exact index of the last verified token ($t_{\text{verified}}$) before any subsequent attention forward pass is initiated.

**WHY**:
Speculative heads write provisional keys and values directly into the KV-cache. If a speculative token is rejected (e.g., base head chooses token $A$, but speculative head 1 chose token $B$), failure to roll back the KV-cache index results in "KV pollution": phantom keys and values persist in context memory. This causes hallucination cascades, non-deterministic attention score corruption, and fatal buffer overflow in context-limited scratchpads.

**WHEN TO APPLY**:
All speculative decoding loops, Multi-Token Prediction architectures (Qwen-Flash-Next MTP, Medusa, Eagle), and multi-draft verification pipelines.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production-grade MTP Speculative Verification and Rollback Contract
from typing import List, Tuple
import torch

class SpeculativeMTPStateGuard:
    def __init__(self, primary_model: torch.nn.Module, mtp_heads: List[torch.nn.Module]):
        self.primary_model = primary_model
        self.mtp_heads = mtp_heads
        self.num_mtp_heads = len(mtp_heads)

    @torch.inference_mode()
    def speculative_step(
        self,
        kv_cache: torch.Tensor,
        current_seq: List[int],
        current_kv_len: int
    ) -> Tuple[List[int], int]:
        """
        Executes one verification step with atomic rollback on mismatch.
        Invariants:
        1. kv_len must strictly reflect verified tokens.
        2. Unverified draft tokens appended during the forward step must be truncated on rejection.
        """
        initial_kv_len = current_kv_len
        last_verified_token = current_seq[-1]
        
        # 1. Base model generates logits for the current token and hidden states
        base_logits, hidden_state, next_kv_len = self.primary_model.forward_one(
            token_id=last_verified_token,
            kv_cache=kv_cache,
            kv_len=current_kv_len
        )
        
        # Determine base model's true choice
        verified_token_1 = int(torch.argmax(base_logits, dim=-1).item())
        
        # 2. Extract predictions from MTP speculative heads
        speculative_candidates: List[int] = []

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-17T01:25:46.099Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797470746099",
    "title": "Multi-Token Prediction (MTP) Speculative Rollback State Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-unsloth-qwen3.8-flash-next-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6649b07dc086941bc0a5ca759cc4c0df59f62cdc0ae02d1905094322a9cd512b"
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
        "Harvested/verified timestamp recorded: 2026-12-17T01:25:46.099Z"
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
  "auth_token": "3f96c95658a2554bca93a2f2c3ffbf5ec1a1c36b3e06803ad73fdbc7fe981d7a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
