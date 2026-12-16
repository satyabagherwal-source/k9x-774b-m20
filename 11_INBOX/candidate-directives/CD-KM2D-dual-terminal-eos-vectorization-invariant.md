# Candidate Directive: [CD-KM2D] Dual-Terminal EOS Vectorization Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-qwen-qwen3-14b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:35:11.274Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-qwen-qwen3-14b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-qwen-qwen3-14b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:35:11.274Z`  
> **Learning ID**: `LEARN-EVO-hf-qwen-qwen3-14b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or executing autoregressive token generation loops for models whose `generation_config.json` specifies `eos_token_id` as an array (e.g., `[151645, 151643]`), the termination condition MUST be implemented as a vectorized set membership or tensor mask operation across the entire EOS token array. Systems MUST NOT cast `eos_token_id` to a single scalar or evaluate only the primary stop token.

**WHY**:
Casting an array `eos_token_id` to an integer (`int(eos_token_id)`) or reading only index 0 in multi-turn conversational agents causes the engine to ignore `<|endoftext|>` (ID 151643) when `<|im_end|>` (ID 151645) is expected, or vice versa. In thinking-mode models, if the agent outputs an end-of-generation delimiter outside a turn context, the engine fails to halt, generating hallucinations until `max_new_tokens` is exhausted, resulting in severe GPU compute waste and context window buffer overflows.

**WHEN TO APPLY**:
Applies to all LLM inference serving engines, custom decoding loops, C++ runtimes (vLLM, TGI, llama.cpp, TensorRT-LLM), and Python orchestration scripts interacting with multi-token EOS definitions.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Union, List, Set
import torch

class AutoregressiveStopCriteria:
    def __init__(self, eos_token_id: Union[int, List[int], Set[int]]):
        if isinstance(eos_token_id, int):
            self.eos_token_ids = {eos_token_id}
        else:
            self.eos_token_ids = set(eos_token_id)
            
        # Pre-allocate pinned tensor for zero-copy GPU verification if using raw tensors
        self.eos_tensor = torch.tensor(list(self.eos_token_ids), dtype=torch.long)

    def is_stop_token(self, token_id: int) -> bool:
        """Scalar check for single-batch token evaluation."""
        return token_id in self.eos_token_ids

    def check_batch_stopped(self, next_tokens: torch.Tensor) -> torch.Tensor:
        """
        Vectorized batch verification.
        next_tokens: shape (batch_size, 1) or (batch_size,)
        Returns: boolean tensor of shape (batch_size,)
        """
        # Ensure device parity without per-step host-to-device synchronization
        if self.eos_tensor.device != next_tokens.device:
            self.eos_tensor = self.eos_tensor.to(next_tokens.device)
            
        # Shape: (batch_size, num_eos_tokens) -> any along last dim
        matches = next_tokens.unsqueeze(-1) == self.eos_tensor
        return matches.any(dim=-1).squeeze(-1)
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Blindly assuming eos_token_id is a scalar integer
def bad_check_stop(next_token: int, generation_config):
    # CRASH OR SILENT FAILURE: If generation_config.eos_token_id is [151645, 151643],
    # comparing int == list returns False ALWAYS!

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:35:11.410Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797410111409",
    "title": "Dual-Terminal EOS Vectorization Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-qwen-qwen3-14b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "3ec09c0955c437256f32580dbfe1cf790dab9742fbbab9de834cabce5bb93e41"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:35:11.410Z"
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
  "auth_token": "e09f00229e5cacd665f26ee69105d3243ec2d2ae7fe2be43d5f3eab091421bd9"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
