# Candidate Directive: [CD-MBHC] RoPE YaRN Boundary Context Extrapolation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-04T09:40:27.023Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-04T09:40:27.023Z`  
> **Learning ID**: `LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When extending transformer context limits past base pre-training boundaries via YaRN (`--rope-scaling yarn`), the engine invocation MUST explicitly configure original base context (`--yarn-orig-ctx`), context scale factor (`--rope-scale`), and KV cache precision (`--cache-type-k bf16 --cache-type-v bf16`), while binding the context length override (`qwen2.context_length=int:<target>`) to avoid attention score underflow and catastrophic VRAM OOM.

**WHY**:
YaRN applies dynamic frequency interpolation across high and low RoPE frequencies. If `yarn-orig-ctx` is unconfigured or mismatching, low-frequency position coordinates are compressed incorrectly, causing attention matrices to collapse into NaN or uniform attention masks. In addition, scaling to $1\text{M}$ ($1,048,576$) tokens with standard FP32 or FP16 KV cache consumes:
$$2 \times 2 \times 64 \times 128 \times 1,048,576 \times N_{\text{layers}} \text{ bytes} \approx \text{Hundreds of Gigabytes}$$
BF16 KV-cache quantization reduces this footprint by $50\%$ without loss of attention dynamic range.

**WHEN TO APPLY**:
Production serving of extended-context models ($>128\text{K}$) running on `llama.cpp` or vLLM backends.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
# Production Invariant Execution Template for 1M Context on 2x RTX 6000 Ada (96GB VRAM)
llama-server \
  -m models/Huihui-Qwen3.8-27B-abliterated-bf16.gguf \
  --mmproj models/mmproj-model-bf16.gguf \
  --port 8080 \
  --host 0.0.0.0 \
  -ngl 99 \
  -fa on \
  -c 1048576 \
  -np 1 \
  --rope-scaling yarn \
  --rope-scale 4 \
  --yarn-orig-ctx 262144 \
  --override-kv qwen2.context_length=int:1048576 \
  --cache-type-k bf16 \
  --cache-type-v bf16 \
  -b 4096 \
  -ub 1024 \
  --jinja
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Arbitrarily increasing context without scaling RoPE parameters or adjusting KV precision
llama-server \
  -m model.gguf \
  -c 1048576 \
  -fa off # Results in quadratic attention memory explosion and immediate CUDA OOM
  # Missing --rope-scaling yarn: Positional encodings out of distribution -> Gibberish output
```

**VERIFICATION METHOD**:
Execute context step stress verification using automated curl checks verifying output perplexity across $1\text{K}$, $32\text{K}$, $128\text{K}$, and $1\text{M}$ injected prompt payloads, validating that logits do not emit `NaN` or repetitive blank spaces.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T09:40:27.168Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796377227168",
    "title": "RoPE YaRN Boundary Context Extrapolation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "372eb2f49db55fb753471edfff1dfad6782413b06cf971536ea7774b8484f9ab"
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
        "Harvested/verified timestamp recorded: 2026-12-04T09:40:27.168Z"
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
  "auth_token": "4ffc8ad325eeff3bf8549aeaed72378b774af439e71c4823f206cc92c3a2a52f"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
