# Candidate Directive: [CD-XINV] Isolated-Context Sub-Agent Execution Boundary Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-internscience-sage-a1.5-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T08:17:13.734Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-internscience-sage-a1.5-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-internscience-sage-a1.5-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T08:17:13.734Z`  
> **Learning ID**: `LEARN-EVO-hf-internscience-sage-a1.5-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When orchestrating sub-agents for parallel task execution and verification, the orchestration coordinator MUST NOT pass the parent's accumulated conversational history directly into the sub-agent's prompt context. Instead, the coordinator MUST synthesize an isolated, deterministic execution packet containing only:
1. The isolated sub-task specification,
2. An immutable read-only snapshot of required schema definitions/tools, and
3. Explicit boundary delimiter tokens (`<|im_start|>`, `<|im_end|>`).

Sub-agent output tokens MUST be sanitized and validated against an explicit JSON/tool contract before being emitted back to the parent context.

**WHY**:
Leaking parent context into sub-agent contexts causes:
* Token budget starvation over the 262,144 context window,
* Context contamination (hallucinations from unverified paths in the parent loop mislead sub-agents),
* Deadlocks where sub-agents mirror parent confirmation bias instead of performing independent verification.

**WHEN TO APPLY**:
Applies to all multi-agent orchestration frameworks (e.g., Agents-A1, AutoGen, CrewAI, LangGraph) driving models with specialized system/grounding tokens (`<|object_ref_start|>`, `<|box_start|>`).

**VERIFIED IMPLEMENTATION PATTERN**:
```python
import json
from dataclasses import dataclass
from typing import Any, Callable, Dict

@dataclass(frozen=True)
class SubAgentTaskPacket:
    task_id: str
    subtask_instruction: str
    target_artifacts: tuple[str, ...]
    max_steps: int = 5

class SubAgentExecutionContext:
    def __init__(self, coordinator_id: str, verifier_callback: Callable[[Dict[str, Any]], bool]):
        self.coordinator_id = coordinator_id
        self.verify = verifier_callback

    def spawn_isolated_execution(
        self,
        packet: SubAgentTaskPacket,
        subagent_engine_call: Callable[[str], str]
    ) -> Dict[str, Any]:
        # Formulate isolated prompt devoid of parent conversation history
        sanitized_prompt = (
            f"<|im_start|>system\n"
            f"You are an isolated verification worker. Task ID: {packet.task_id}.\n"
            f"Perform only the requested subtask. Return output strictly in valid JSON format.<|im_end|>\n"
            f"<|im_start|>user\n"
            f"Instruction: {packet.subtask_instruction}\n"
            f"Target Artifacts: {list(packet.target_artifacts)}<|im_end|>\n"
            f"<|im_start|>assistant\n"

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T08:17:13.914Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797409033914",
    "title": "Isolated-Context Sub-Agent Execution Boundary Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-internscience-sage-a1.5-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6841ac8c30ddb73fe7864768c59c8d2fcfdf8a4f40b801750516db6ad8b1ec79"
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
        "Harvested/verified timestamp recorded: 2026-12-16T08:17:13.914Z"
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
  "auth_token": "d2b5450e68de17dd2a864510a0f5ac4e1f52df43b0f9bb4f2d080226a3e13b83"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
