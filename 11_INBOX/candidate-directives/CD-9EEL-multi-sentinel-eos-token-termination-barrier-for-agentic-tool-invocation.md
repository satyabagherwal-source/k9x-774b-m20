# Candidate Directive: [CD-9EEL] Multi-Sentinel EOS Token Termination Barrier for Agentic Tool Invocation

<!-- PROVENANCE_START
{
  "source_repository": "hf-nex-agi-nex-n2.6-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T17:01:24.707Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-nex-agi-nex-n2.6-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-nex-agi-nex-n2.6-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T17:01:24.707Z`  
> **Learning ID**: `LEARN-EVO-hf-nex-agi-nex-n2.6-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Autonomous agent generation pipelines parsing structured tool invocations and user-agent multi-turn conversations MUST NOT rely on a single scalar `eos_token_id`. The inference runtime and generation configurations MUST configure a closed set of termination IDs that include:
1. Canonical End-of-Text (`<|endoftext|>`),
2. Turn boundaries (`<|user|>`, `<|observation|>`),
3. Protocol-specific execution markers.

Furthermore, decoders MUST verify the exact matching token ID on stream boundary interruptions without stripping semantic delimiter state.

**WHY**:
In agentic workflows, if an agent emits a tool call and encounters a tool boundary (`<|observation|>`) that is not recognized as a legitimate terminal token, the autoregressive generation loop continues into reasoning hallucination, appending dummy tool outputs or fabricating synthetic user turns. This creates repetitive reasoning chains and degrades tool-list adherence.

**WHEN TO APPLY**:
All tool-calling agent runtimes, OpenAI-compatible proxy gateways, and inference serving engines (e.g., SGLang, vLLM).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Union, Set
from dataclasses import dataclass

@dataclass(frozen=True)
class GenerationStopContract:
    eos_token_ids: Set[int]
    pad_token_id: int
    observation_token_id: int

    @classmethod
    def from_config(cls, generation_config: dict, tokenizer_vocab: dict) -> "GenerationStopContract":
        eos_ids = generation_config.get("eos_token_id", [])
        if isinstance(eos_ids, int):
            eos_ids = [eos_ids]
        
        # Mandatory agentic multi-EOS set from Nex-N2.6 architecture
        # 154820: <|endoftext|>, 154827: Tool execution barrier, 154829: Observation barrier
        required_terminals = {154820, 154827, 154829}
        combined_eos = set(eos_ids).union(required_terminals)

        return cls(
            eos_token_ids=combined_eos,
            pad_token_id=generation_config.get("pad_token_id", 154820),
            observation_token_id=tokenizer_vocab.get("<|observation|>", 154829)
        )

    def is_generation_complete(self, token_id: int) -> bool:
        # Zero-overhead O(1) set-membership check during autoregressive token emission
        return token_id in self.eos_token_ids
```

**NEGATIVE CONSTRAINT**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T17:01:24.909Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798736484909",
    "title": "Multi-Sentinel EOS Token Termination Barrier for Agentic Tool Invocation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-nex-agi-nex-n2.6-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "28335b3e64883ccb13d6452f8b86c0de87b94d1167b16f961f19d58932cdd4c7"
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
        "Harvested/verified timestamp recorded: 2026-12-31T17:01:24.909Z"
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
  "auth_token": "2c9832f4c422820abcdc1428b069723c10b6e1bcec455f7ab8c33a4c88129bdc"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
