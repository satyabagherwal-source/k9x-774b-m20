# Candidate Directive: [CD-UZDD] Multi-Terminus Token Union Invariant in Agentic Inference Engines

<!-- PROVENANCE_START
{
  "source_repository": "hf-radixark-daisyrose-27b-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-09T08:17:33.688Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-radixark-daisyrose-27b-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-radixark-daisyrose-27b-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-09T08:17:33.688Z`  
> **Learning ID**: `LEARN-EVO-hf-radixark-daisyrose-27b-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
Inference orchestrators, generation loops, and local serving workers **MUST** parse the complete union of `eos_token_id` declarations across both `generation_config.json` and `config.json`. The termination check **MUST** be implemented as an $O(1)$ hash set or boolean bitmask lookup over the resolved token set rather than a scalar integer equality check (`generated_token == eos_token_id`).

**WHY**:
Modern instruction-tuned and RL-tuned multi-turn agent models define multiple end-of-turn conditions: raw sequence boundary (`<|endoftext|>`, ID 248044) and conversational turn termination (`<|im_end|>`, ID 248046). If the generation client resolves only `config.json`'s scalar `eos_token_id` (248044), the engine fails to halt when the model outputs `<|im_end|>` (248046). The agent continues generating hallucinations, self-generating simulated user prompts, or exhausting the context budget with runaway microtask loops.

**WHEN TO APPLY**:
- Any text generation loop interacting with ChatML, multi-turn dialogue, or agent tool calling architectures.
- Any engine reading HF Hub model repositories containing both `config.json` and `generation_config.json`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
from typing import Union, List, Set, Any
import json
from pathlib import Path

def resolve_terminal_token_set(config_path: Path, generation_config_path: Optional[Path] = None) -> Set[int]:
    """
    Extracts the invariant union of all valid sequence terminus tokens.
    """
    terminal_tokens: Set[int] = set()

    with open(config_path, "r", encoding="utf-8") as f:
        cfg = json.load(f)
        # config.json can nest text_config or define at root
        text_cfg = cfg.get("text_config", cfg)
        eos = text_cfg.get("eos_token_id")
        if isinstance(eos, int):
            terminal_tokens.add(eos)
        elif isinstance(eos, list):
            terminal_tokens.update(eos)

    if generation_config_path and generation_config_path.exists():
        with open(generation_config_path, "r", encoding="utf-8") as f:
            gen_cfg = json.load(f)
            gen_eos = gen_cfg.get("eos_token_id")
            if isinstance(gen_eos, int):
                terminal_tokens.add(gen_eos)
            elif isinstance(gen_eos, list):
                terminal_tokens.update(gen_eos)

    if not terminal_tokens:
        raise ValueError("FATAL: No EOS tokens could be extracted from configuration manifests.")

    return terminal_tokens

def evaluate_sequence_termination(
    token_id: int,
    terminal_tokens: Set[int]

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T08:17:33.840Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796804253840",
    "title": "Multi-Terminus Token Union Invariant in Agentic Inference Engines",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-radixark-daisyrose-27b-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "108bf2b85b99677ae347a80b6bbcbfcf21423a7923a9bd84eab76f233c6c2467"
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
        "Harvested/verified timestamp recorded: 2026-12-09T08:17:33.840Z"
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
  "auth_token": "00616f0ea4468a406fa15fb2ae50b1ecd5c3632ba3324403bdfa6cddce56afd2"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
