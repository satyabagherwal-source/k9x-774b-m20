# Candidate Directive: [CD-T08Q] Multi-Token Termination Boundary Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-12T12:18:58.891Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-autotrust-gev-26b-decide-nvfp4-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-12T12:18:58.891Z`  
> **Learning ID**: `LEARN-EVO-hf-autotrust-gev-26b-decide-nvfp4-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When configuring inference runtimes (e.g., vLLM, Hugging Face `generate`, Triton) for multi-turn models with specialized agent turns, tool calls, and final decisions, the system MUST configure an immutable collection of terminal token IDs matching all defined termination markers (`eos_token_id` list). The runtime MUST NOT accept a single scalar integer representation of `eos_token_id` whenever conversational turn markers (e.g., `<turn|>`) or tool call bounds (e.g., `<tool_call|>`) exist.

**WHY**:
Models trained with structured turn sequences treat `<turn|>` and `<eos>` as orthogonal stopping points. If the inference harness unwraps `eos_token_id = [1, 106, 50]` to `1` (taking only the primary `<eos>`), the model will continue outputting tokens past turn completions. In agentic tool execution, the model will hallucinate user turns, forge simulated environment responses, or exhaust the context window through runaway generation.

**WHEN TO APPLY**:
In all generation configurations, inference servers, and custom sampling loops processing structured conversation formats (Gemma, Llama-3-Instruct, ChatML, Hermes).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Sequence, Union, Set
import torch

class MultiStopTokenManager:
    """
    Enforces rigorous multi-stop token tracking during autoregressive generation.
    """
    def __init__(self, raw_eos_token_id: Union[int, Sequence[int]]):
        if isinstance(raw_eos_token_id, int):
            self._eos_set: Set[int] = {raw_eos_token_id}
        elif isinstance(raw_eos_token_id, (list, tuple, set)):
            if len(raw_eos_token_id) == 0:
                raise ValueError("eos_token_id set cannot be empty.")
            self._eos_set = set(int(t) for t in raw_eos_token_id)
        else:
            raise TypeError(f"Invalid eos_token_id type: {type(raw_eos_token_id)}")

    @property
    def terminal_token_ids(self) -> Set[int]:
        return self._eos_set

    def is_terminal(self, token_id: int) -> bool:
        return token_id in self._eos_set

    def filter_active_sequences(
        self, 
        current_token_batch: torch.Tensor, 
        finished_mask: torch.Tensor
    ) -> torch.Tensor:
        """
        Updates finished_mask in-place across the batch.
        Args:
            current_token_batch: Shape (BatchSize, 1) or (BatchSize,)
            finished_mask: Shape (BatchSize,), Boolean Tensor
        """
        flattened = current_token_batch.view(-1)
        # Vectorized inclusion check across all eos variants
        match = torch.zeros_like(finished_mask, dtype=torch.bool)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-12T12:18:59.066Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797077939066",
    "title": "Multi-Token Termination Boundary Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-autotrust-gev-26b-decide-nvfp4-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "2f58ea4a1d5860efc8f9ce5f74725edd52999438448baae38d41893478cca23e"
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
        "Harvested/verified timestamp recorded: 2026-12-12T12:18:59.066Z"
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
  "auth_token": "71984055590ce563aee8a91185826b8d0af16f024443991459016b3f4e92320f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
