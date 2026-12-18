# Candidate Directive: [CD-ILWQ] Invariant Multi-EOS Sequence Termination Contract

<!-- PROVENANCE_START
{
  "source_repository": "hf-blackfrost-ai-cyber-frost-35b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T12:48:54.713Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-blackfrost-ai-cyber-frost-35b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T12:48:54.713Z`  
> **Learning ID**: `LEARN-EVO-hf-blackfrost-ai-cyber-frost-35b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or fine-tuning conversational and instruction-tuned Large Language Models that feature explicit container delimiters (such as ChatML `<|im_start|>` and `<|im_end|>`), the runtime generation engine and tokenizer MUST register all termination tokens in an immutable set (`Set<int>`) and evaluate sequence termination against this set at every autoregressive step. Systems MUST NOT collapse multiple EOS tokens into a single scalar ID.

**WHY**:
In conversational architectures (e.g., Qwen/Cyber-Frost), `<|im_end|>` (Token ID 248046) signals the boundary of an individual conversational turn, whereas `<|endoftext|>` (Token ID 248044) signals dataset stream exhaustion. If an inference runtime only monitors `tokenizer.eos_token_id` as a scalar pointing to 248044, the model will output `<|im_end|>`, fail to halt, synthesize hallucinated `<|im_start|>user` tokens, and generate runaway self-dialogue. This results in context explosion, unconstrained GPU memory consumption, and severe billing/latency degradation.

**WHEN TO APPLY**:
All autoregressive generation loops, KV-cache managers, vLLM custom serving engines, TensorRT-LLM orchestrators, and agent tool execution harnesses interacting with multi-token or ChatML-based LLMs.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Set, List, Union
import torch

class SequenceTerminationMonitor:
    """
    Guarantees strict termination detection across scalar and vectorized token streams.
    Prevents runaway multi-turn generation traps.
    """
    def __init__(self, eos_token_ids: Union[int, List[int], Set[int]]):
        if isinstance(eos_token_ids, int):
            self._eos_set: Set[int] = {eos_token_ids}
        else:
            self._eos_set: Set[int] = set(eos_token_ids)
            
        if not self._eos_set:
            raise ValueError("EOS token set cannot be empty. Autoregressive loop would diverge.")
            
        # Convert to tensor for zero-copy device-level matching
        self._eos_tensor: torch.Tensor = torch.tensor(
            list(self._eos_set), dtype=torch.long
        )

    @property
    def termination_token_ids(self) -> Set[int]:
        return self._eos_set

    def is_terminated_scalar(self, token_id: int) -> bool:
        return token_id in self._eos_set

    def get_terminated_batch_mask(self, token_ids: torch.Tensor) -> torch.Tensor:
        """
        Evaluates batch of generated token IDs against EOS set.
        token_ids: shape [BatchSize] or [BatchSize, 1]
        Returns boolean tensor of shape [BatchSize]
        """
        device = token_ids.device
        if self._eos_tensor.device != device:
            self._eos_tensor = self._eos_tensor.to(device)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T12:48:54.886Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797598134886",
    "title": "Invariant Multi-EOS Sequence Termination Contract",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-blackfrost-ai-cyber-frost-35b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e691c6947c6f1b4cffe6a73f4f7034da32ac6017794db4fd93e185aa6019ef23"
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
        "Harvested/verified timestamp recorded: 2026-12-18T12:48:54.887Z"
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
  "auth_token": "a72d6992e6a091778f5b5c18672664350be1a7731d772fe92e6e68ff18cb8f7a"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
