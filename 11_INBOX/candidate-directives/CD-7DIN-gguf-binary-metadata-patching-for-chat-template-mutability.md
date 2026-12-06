# Candidate Directive: [CD-7DIN] GGUF Binary Metadata Patching for Chat Template Mutability

<!-- PROVENANCE_START
{
  "source_repository": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-06T10:00:09.889Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-06T10:00:09.889Z`  
> **Learning ID**: `LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When serving or packaging GGUF models where runtime inference behavior (such as chain-of-thought, thinking traces, or system prompts) must be strictly governed across heterogeneous runtimes (`llama.cpp`, `vLLM`, `ollama`), engineers MUST NOT rely solely on client-side CLI flags (e.g., `--reasoning off`). Engineers MUST mutate and compile the embedded GGUF header metadata (`tokenizer.chat_template`) directly inside the binary file to create immutable behavioral invariants at the model layer.

**WHY**:
Client runtimes frequently override or ignore client-side parameters due to runtime-injected defaults (e.g., `llama.cpp` forcing `enable_thinking=True` inside its Jinja context evaluation when the template exposes the parameter). If the chat template contains conditional branches dependent on variables that default to truthy inside the inference server, clients experience unprompted reasoning token explosion, 3x–5x latency increases, context truncation, and broken API schemas.

**WHEN TO APPLY**:
- Preparing model weights for local execution engines (`llama.cpp`, Ollama, LM Studio).
- Supporting dual-mode reasoning (thinking-enabled vs. direct-response) where client runtime behavior is outside orchestrator control.
- Publishing quantization matrices where the original upstream chat template assumes server-side conditioning that client runtimes lack.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
#!/usr/bin/env python3
"""
Production script to patch embedded GGUF chat templates without re-quantizing weights.
Preserves byte-identical tensor offsets while modifying key-value metadata headers.
"""
import struct
from pathlib import Path
import gguf

def patch_gguf_chat_template(input_path: Path, output_path: Path, new_template: str) -> None:
    reader = gguf.GGUFReader(str(input_path))
    
    # Locate existing chat template
    field = reader.get_field("tokenizer.chat_template")
    if field is None:
        raise KeyError("Target GGUF lacks 'tokenizer.chat_template' metadata key.")

    # Create writer preserving architecture, endianness, and alignment
    writer = gguf.GGUFWriter(
        path=str(output_path),
        arch=reader.fields["general.architecture"].contents.tobytes().decode("utf-8").strip("\x00")
    )

    # Clone all metadata fields except the targeted chat template
    for key, field in reader.fields.items():
        if key == "tokenizer.chat_template":
            writer.add_chat_template(new_template)
            continue
        
        # Preserve existing metadata key-value pairs
        writer.add_key_value(key, field.data, field.types)

    # Link/Copy tensors without re-quantization (zero-copy memory mapping)
    for tensor in reader.tensors:
        writer.add_tensor(
            name=tensor.name,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T10:00:10.030Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796551210030",
    "title": "GGUF Binary Metadata Patching for Chat Template Mutability",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "25ea235075fffe9ead400f66de8b64ca949c379788e870ef9ac51704bb1c0143"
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
        "Harvested/verified timestamp recorded: 2026-12-06T10:00:10.030Z"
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
  "auth_token": "eb7e038fa401bd3b8cd86d5a534e8f1114ef739d21194c11135f815ca24a2f30"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
