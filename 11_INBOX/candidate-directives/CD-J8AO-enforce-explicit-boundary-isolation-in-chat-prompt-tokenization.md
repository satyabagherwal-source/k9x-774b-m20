# Candidate Directive: [CD-J8AO] Enforce Explicit Boundary Isolation in Chat Prompt Tokenization

<!-- PROVENANCE_START
{
  "source_repository": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-24T10:39:26.964Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-meta-llama-llama-2-7b-chat-hf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-24T10:39:26.964Z`  
> **Learning ID**: `LEARN-EVO-hf-meta-llama-llama-2-7b-chat-hf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When formatting chat completions for models utilizing character-sequence delimiters (such as LLaMA-2's `[INST]` / `[/INST]`) rather than distinct vocabulary tokens, systems MUST NOT rely on string concatenation before tokenization; they MUST either enforce explicit tokenizer-level prompt templates with deterministic whitespace stripping or tokenize segments independently, appending fixed control IDs programmatically.

**WHY**:
Character-sequence delimiters are parsed by SentencePiece tokenizers into different token IDs depending on preceding whitespace (e.g., `"[INST]"` without leading space vs `" [INST]"` with leading space tokenizes into `[518, 25580, 29962]` vs `[29871, 518, 25580, 29962]`). A single stray whitespace alters the model's self-attention patterns, leading to systemic performance degradation, prompt escape vulnerabilities, and catastrophic EOS emission failures.

**WHEN TO APPLY**:
All inference servers, agent execution loops, and fine-tuning pipelines invoking LLaMA-2, Mistral, or any transformer variant relying on text-delimited instruction wrappers.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import List, Dict

def build_llama2_chat_prompt(messages: List[Dict[str, str]], add_generation_prompt: bool = True) -> str:
    """
    Constructs a structurally invariant LLaMA-2 Chat prompt string.
    Ensures zero whitespace pollution around [INST], [/INST], <<SYS>>, and <</SYS>>.
    """
    B_INST, E_INST = "[INST]", "[/INST]"
    B_SYS, E_SYS = "<<SYS>>\n", "\n<</SYS>>\n\n"
    
    formatted_tokens: List[str] = []
    system_prompt = ""
    
    # Extract system prompt if present
    first_idx = 0
    if messages and messages[0]["role"] == "system":
        system_prompt = f"{B_SYS}{messages[0]['content'].strip()}{E_SYS}"
        first_idx = 1
        
    for i in range(first_idx, len(messages), 2):
        user_msg = messages[i]
        assert user_msg["role"] == "user", f"Expected 'user' role at index {i}, got {user_msg['role']}"
        
        user_text = user_msg["content"].strip()
        if i == first_idx and system_prompt:
            user_text = f"{system_prompt}{user_text}"
            
        if i + 1 < len(messages):
            assistant_msg = messages[i + 1]
            assert assistant_msg["role"] == "assistant", f"Expected 'assistant' role at index {i+1}"
            assistant_text = assistant_msg["content"].strip()
            # Invariant: <s> [INST] {content} [/INST] {content} </s>
            formatted_tokens.append(f"<s>{B_INST} {user_text} {E_INST} {assistant_text} </s>")
        else:
            # Trailing turn
            formatted_tokens.append(f"<s>{B_INST} {user_text} {E_INST}")
            
    prompt = "".join(formatted_tokens)

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T10:39:27.166Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798108767166",
    "title": "Enforce Explicit Boundary Isolation in Chat Prompt Tokenization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-meta-llama-llama-2-7b-chat-hf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e93d99701258def8d3f4de065e9de801522f5334ede0200d454dd4e62c914f85"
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
        "Expresses generalized engineering invariants (5 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-24T10:39:27.167Z"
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
  "auth_token": "445e0dfc2e8b48082856d57c174db5420e463c60f8029c1750541acf0d842af0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
