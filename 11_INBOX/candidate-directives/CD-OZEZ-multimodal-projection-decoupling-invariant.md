# Candidate Directive: [CD-OZEZ] Multimodal Projection Decoupling Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-02T11:03:09.757Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-02T11:03:09.757Z`  
> **Learning ID**: `LEARN-EVO-hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When packaging and distributing quantized multimodal models (VLMs/Audio-LLMs) via serialized GGUF or ONNX containers, the multimodal projector weights (`mmproj`) MUST remain isolated in unquantized FP16/BF16 format, and MUST NOT be merged or co-quantized into low-bit integer formats (`Q4_K`, `IQ3`, `Q2_K`) alongside the transformer language backbone.

**WHY**:
Vision transformer patch embeddings and cross-attention projectors exhibit extreme sensitivity to quantization noise. Applying k-quant block quantization or non-linear importance matrix quantization (`imatrix`) to spatial projection matrices introduces irreversible semantic drift, resulting in hallucinated bounding boxes, severe OCR degradation, and structural image classification collapse, while yielding negligible RAM savings (<1.5 GB total savings vs 20–50 GB language model savings).

**WHEN TO APPLY**:
Applies to all multimodal model quantization pipelines, `llama.cpp` `mmproj` export workflows, TensorRT-LLM multimodal builds, and edge inference container packaging.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
# Production GGUF Packaging Script for Multimodal Separation
import subprocess
from pathlib import Path

def package_multimodal_gguf(
    hf_model_dir: Path,
    output_dir: Path,
    quant_type: str = "Q4_K_M",
    imatrix_file: Path | None = None
) -> None:
    output_dir.mkdir(parents=True, exist_ok=True)
    
    # 1. Extract and serialize mmproj strictly in FP16
    mmproj_output = output_dir / "mmproj-model-f16.gguf"
    subprocess.run([
        "python3", "examples/llava/convert_image_encoder_to_gguf.py",
        "-m", str(hf_model_dir),
        "--output-dir", str(output_dir),
        "--clip-model-is-vision",
    ], check=True)
    
    # 2. Convert base language/MoE backbone to intermediate F16 GGUF
    base_f16 = output_dir / "model-base-f16.gguf"
    subprocess.run([
        "python3", "convert_hf_to_gguf.py",
        str(hf_model_dir),
        "--outtype", "f16",
        "--outfile", str(base_f16)
    ], check=True)
    
    # 3. Quantize ONLY the language backbone
    quant_output = output_dir / f"model-{quant_type}.gguf"
    quant_cmd = [
        "./llama-quantize",
    ]
    if imatrix_file and imatrix_file.exists():
        quant_cmd.extend(["--imatrix", str(imatrix_file)])
    quant_cmd.extend([str(base_f16), str(quant_output), quant_type])

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-02T11:03:09.896Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796209389895",
    "title": "Multimodal Projection Decoupling Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-openbmb-minicpm-v-4.7-35b-a3b-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "59a41c95410fd7eabd2613faeb8401bb87554472b8bb7eb86f9723e793aa4215"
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
        "Harvested/verified timestamp recorded: 2026-12-02T11:03:09.896Z"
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
  "auth_token": "7fa763fdfe435de4665f3361d9103c67a072a9284745919fffbdeb1db4e314a5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
