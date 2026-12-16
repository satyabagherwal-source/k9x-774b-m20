# Candidate Directive: [CD-2GXE] Mandatory Uncoupling of Token Embeddings from Output Projection in Vocabulary Extension

<!-- PROVENANCE_START
{
  "source_repository": "hf-huggingfacebio-carbon-x-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-16T12:05:01.695Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huggingfacebio-carbon-x-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huggingfacebio-carbon-x-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-16T12:05:01.695Z`  
> **Learning ID**: `LEARN-EVO-hf-huggingfacebio-carbon-x-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When expanding an existing pretrained foundational model with specialized domain-specific tokens exceeding $2\%$ of base vocabulary size, the model configuration MUST set `tie_word_embeddings = false`.

**WHY**:
Weight tying forces the model to use the exact same matrix for input token embedding ($\mathbf{E}$) and output logit projection ($\mathbf{W}_{lm} = \mathbf{E}$). In multi-task language-biology models, specialized tokens appear with extreme frequency in genomic blocks, but are virtually absent in general instruction sentences. If tied, massive gradient updates backpropagating from output loss will destabilize input embeddings of adjacent representations, leading to catastrophic representation collapse on standard natural language tasks.

**WHEN TO APPLY**:
During model surgery, continual pretraining, or vocabulary expansion of any transformer architecture (Llama, Qwen, Mistral) where a new discrete modality is injected into the vocabulary.

**VERIFIED IMPLEMENTATION PATTERN**:
```json
{
  "architectures": [
    "Qwen3ForCausalLM"
  ],
  "tie_word_embeddings": false,
  "vocab_size": 157184,
  "hidden_size": 5120
}
```

```python
import torch
import torch.nn as nn

def verify_untied_embeddings(model: nn.Module) -> None:
    """Ensure embedding weights and output LM head weights are separate tensors."""
    input_embeddings = model.get_input_embeddings().weight
    output_embeddings = model.get_output_embeddings().weight
    
    assert input_embeddings is not output_embeddings, (
        "FATAL: Word embeddings are tied. Output projection matrix must be "
        "independent during specialized multimodal vocabulary expansion."
    )
    assert input_embeddings.data_ptr() != output_embeddings.data_ptr(), (
        "FATAL: Memory pointer aliasing detected between input and output weights."
    )
```

**NEGATIVE CONSTRAINT**:
```python
# ANTI-PATTERN: Enabling weight tying during continual pre-training of specialized vocabularies
config.tie_word_embeddings = True
model = AutoModelForCausalLM.from_config(config)
# LM head shares storage with input embeddings:
assert model.lm_head.weight is model.model.embed_tokens.weight
# High-frequency biological tokens cause severe gradient displacement in shared input spaces!
```

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-16T12:05:01.873Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797422701873",
    "title": "Mandatory Uncoupling of Token Embeddings from Output Projection in Vocabulary Extension",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huggingfacebio-carbon-x-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "404f070f1b59b1a8c926f8993e275aabfe2f297e29824edb75eec073444b67e9"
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
      "score": 0.8,
      "is_generic_pattern": true,
      "has_local_paths": false,
      "findings": [],
      "details": [
        "Free of local workstation path artifacts",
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
        "Harvested/verified timestamp recorded: 2026-12-16T12:05:01.873Z"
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
  "auth_token": "488a6a64f3d4e1cddc792935cb0672b62a2315a75245eeb011848561da6061de"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
