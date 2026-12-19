# Candidate Directive: [CD-46Z6] Dual-EOT Generative Turn Termination Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-19T11:29:23.367Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-meta-llama-3-8b-instruct-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-19T11:29:23.367Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-meta-llama-3-8b-instruct-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or executing autoregressive token generation on chat-instruct Large Language Models utilizing turn-based control syntax, the inference loop MUST check for stop conditions against an explicitly configured BitSet/HashSet containing both the turn boundary token (`<|eot_id|>`) and the sequence termination token (`<|end_of_text|>`). Generative engines MUST NOT rely solely on the model's nominal `eos_token_id`.

**WHY**:
In Llama 3's instruction tuning schema, the nominal `eos_token_id` in configuration files is frequently mapped to `<|end_of_text|>` (ID `128001`). However, during multi-turn instruction execution, the model signals completion of its response using `<|eot_id|>` (ID `128009`). If an execution engine evaluates only `token == eos_token_id`, the model enters an infinite generative feedback loop, fabricating synthetic dialogue turns (`<|start_header_id|>user...`), hallucinating user inputs, and exhausting the generation context window.

**WHEN TO APPLY**:
Apply to all inference runtimes, streaming handlers, agent tool-execution loops, and API proxy layers interfacing with Llama-3-derived architectures (e.g., vLLM, Hugging Face `TextStreamer`, TensorRT-LLM, custom CUDA C++ kernels).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, Iterable, Optional
import torch

class LLama3GenerationLoopGuard:
    """
    Guarantees strict halt invariants across Llama-3 conversational generation,
    preventing multi-turn hallucination leakage and context exhaustion.
    """
    def __init__(self, eot_token_ids: Optional[Set[int]] = None):
        # 128001: <|end_of_text|>, 128009: <|eot_id|>
        self.stop_token_ids: Set[int] = eot_token_ids if eot_token_ids is not None else {128001, 128009}

    def should_terminate(self, next_token_id: int) -> bool:
        return next_token_id in self.stop_token_ids

    def generate_step(
        self,
        model: torch.nn.Module,
        input_ids: torch.Tensor,
        max_new_tokens: int,
        kv_cache: Optional[torch.Tensor] = None
    ) -> Iterable[int]:
        current_token = input_ids
        for _ in range(max_new_tokens):
            with torch.inference_mode():
                logits, kv_cache = model(current_token, kv_cache=kv_cache)
                next_token = torch.argmax(logits[:, -1, :], dim=-1).item()
            
            if self.should_terminate(next_token):
                break
                
            yield next_token
            current_token = torch.tensor([[next_token]], device=input_ids.device)
```

**NEGATIVE CONSTRAINT**:
```python
# FAILS: Causes run-away generation loops in multi-turn Llama 3 setups

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-19T11:29:23.535Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797679763535",
    "title": "Dual-EOT Generative Turn Termination Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-meta-llama-3-8b-instruct-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "375bace54ebd2676c9aa5cab96ba3f2cdddd2336a903c71edc196b0284742c6e"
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
        "Harvested/verified timestamp recorded: 2026-12-19T11:29:23.536Z"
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
  "auth_token": "9748c58aaf0599f5127093a79d1072765c9526369c5266ffbb1fb32b3bf76d58"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
