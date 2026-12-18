# Candidate Directive: [CD-APR4] Multi-Turn Role Delimiter State Isolation

<!-- PROVENANCE_START
{
  "source_repository": "hf-google-medgemma-2-e4b-it-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-18T08:02:50.281Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-google-medgemma-2-e4b-it-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-18T08:02:50.281Z`  
> **Learning ID**: `LEARN-EVO-hf-google-medgemma-2-e4b-it-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
Prompt construction engines and inference pipelines interfacing with MedGemma-2-IT MUST enforce strict tokenized chat templates using verbatim `<start_of_turn>user\n...<end_of_turn>\n<start_of_turn>model\n` boundaries. Raw string interpolation without explicit tokenizer control token mapping MUST NOT be permitted.

**WHY**:
Medical instruction tuning conditions the model on unambiguous conversational turns. Raw concatenation leads to prompt injection vulnerabilities where patient-provided inputs overwrite system-level safety instructions or clinical framing. Crucially, failing to strip `<end_of_turn>` tokens from prompt prefixes causes the generative loop to emit immediate EOS markers, generating empty clinical responses.

**WHEN TO APPLY**:
All pre-processing pipelines, agent harnesses, and model serving endpoints (Triton, vLLM, FastChat) handling multi-turn conversational inference.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict

class GemmaChatTemplateFormatter:
    BOS_TOKEN = "<bos>"
    START_TURN = "<start_of_turn>"
    END_TURN = "<end_of_turn>"
    
    ALLOWED_ROLES = {"user", "model"}

    @classmethod
    def format_turn(cls, messages: List[Dict[str, str]], add_generation_prompt: bool = True) -> str:
        formatted_prompt = cls.BOS_TOKEN
        for idx, message in enumerate(messages):
            role = message["role"]
            content = message["content"].strip()
            if role not in cls.ALLOWED_ROLES:
                raise ValueError(f"Role '{role}' is invalid. Gemma-2-IT strictly supports {cls.ALLOWED_ROLES}")
            
            # Prevent token collision attacks inside content
            sanitized_content = content.replace(cls.START_TURN, "").replace(cls.END_TURN, "")
            formatted_prompt += f"{cls.START_TURN}{role}\n{sanitized_content}{cls.END_TURN}\n"
            
        if add_generation_prompt:
            formatted_prompt += f"{cls.START_TURN}model\n"
            
        return formatted_prompt
```

**NEGATIVE CONSTRAINT**:
```python
# CRITICAL DEFECT: Casual string formatting permitting injection and token misalignment
def unsafe_chat_format(user_prompt: str, history: list) -> str:
    # Direct interpolation allows user input to inject fake model turns or break generation
    return f"User: {user_prompt}\nAssistant: " # REJECTED: Missing BOS and turn-delimiters
```

**VERIFICATION METHOD**:
```python

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-18T08:02:50.464Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797580970464",
    "title": "Multi-Turn Role Delimiter State Isolation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-google-medgemma-2-e4b-it-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e7cb1e4a7cb277e2f4cdd6cf0b320f3e1b3b75e1b0e8fc96a4a902d8bd7502d9"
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
        "Harvested/verified timestamp recorded: 2026-12-18T08:02:50.464Z"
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
  "auth_token": "6096c8562296188303ff3226404a186120746ab205925813f3699665ffaf3b09"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
