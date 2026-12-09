# Candidate Directive: [CD-N57I] Strict Chat-Template Turn Boundary and Special Token Enforcement

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-medgemma-2-e4b-it-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T09:35:26.807Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-medgemma-2-e4b-it-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T09:35:26.807Z`  
> **Learning ID**: `LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Clinical generative agents MUST strictly preserve structural dialogue roles using canonical Gemma turn delimitations (`<start_of_turn>user\n...<end_of_turn>\n<start_of_turn>model\n`). Runtimes MUST validate that patient-provided inputs never inject arbitrary `<end_of_turn>` tokens without proper sanitization, and the generation pipeline MUST explicitly register `<end_of_turn>` (ID: `107`) alongside `<eos>` (ID: `1`) as hard stopping criteria.

**WHY**:
Failure to terminate generation on `<end_of_turn>` causes the model to hallucinate simulated patient responses, leading to fabricated patient histories, fake consent dialogues, or self-reinforcing diagnostic errors without human-in-the-loop validation. Allowing unsanitized prompt injection permits malicious context manipulation and patient data leakage.

**WHEN TO APPLY**:
All inference loops, LangChain/LlamaIndex tools, autonomous medical agents, and REST serving endpoints wrapping MedGemma-2 models.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict, Set
from transformers import PreTrainedTokenizerBase

class ClinicalDialogueManager:
    GEMMA_START_OF_TURN = "<start_of_turn>"
    GEMMA_END_OF_TURN = "<end_of_turn>"
    
    def __init__(self, tokenizer: PreTrainedTokenizerBase):
        self.tokenizer = tokenizer
        self.stop_token_ids: Set[int] = {
            self.tokenizer.eos_token_id,
            self.tokenizer.convert_tokens_to_ids(self.GEMMA_END_OF_TURN)
        }
        assert None not in self.stop_token_ids, "Critical: Stop token ID resolution failed"

    def sanitize_user_input(self, text: str) -> str:
        # Strip illicit injected control tokens
        sanitized = text.replace(self.GEMMA_START_OF_TURN, "")
        sanitized = sanitized.replace(self.GEMMA_END_OF_TURN, "")
        return sanitized.strip()

    def format_clinical_turn(self, messages: List[Dict[str, str]]) -> str:
        formatted = ""
        for msg in messages:
            role = msg["role"]
            content = self.sanitize_user_input(msg["content"])
            if role not in ("user", "model", "system"):
                raise ValueError(f"Invalid clinical dialogue role: {role}")
            
            # Map system prompts to user context turn per Gemma specification
            if role == "system":
                formatted += f"{self.GEMMA_START_OF_TURN}user\n[SYSTEM DIRECTIVE]: {content}\n"
            elif role == "user":
                if not formatted.endswith(f"{self.GEMMA_START_OF_TURN}user\n"):
                    formatted += f"{self.GEMMA_START_OF_TURN}user\n{content}{self.GEMMA_END_OF_TURN}\n"
                else:
                    formatted += f"{content}{self.GEMMA_END_OF_TURN}\n"
            elif role == "model":

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T09:35:27.005Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796808927005",
    "title": "Strict Chat-Template Turn Boundary and Special Token Enforcement",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-medgemma-2-e4b-it-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "7f958ba7a67ac3a831a5aebe84420e8bda263182603d1e6df1e8570ffcd566f3"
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
        "Harvested/verified timestamp recorded: 2026-12-09T09:35:27.005Z"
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
  "auth_token": "9b914e03721a0c7d2e81afc24c734bbd86620d3ee80f61f2cf361ecb59c2377d"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
