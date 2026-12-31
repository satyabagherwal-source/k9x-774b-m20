# Candidate Directive: [CD-Z1NR] [YaRN RoPE Extended Context Co-Design Invariant]

<!-- PROVENANCE_START
{
  "source_repository": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-31T11:45:25.858Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-31T11:45:25.858Z`  
> **Learning ID**: `LEARN-EVO-hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When extending a model's context window via YaRN (`--rope-scaling yarn`), the runtime CLI arguments MUST satisfy the mathematical equality:
$$\text{context\_length} = \text{orig\_context} \times \text{rope\_scale}$$
Furthermore, the `--override-kv` context parameter MUST match the command-line context `-c` parameter precisely. KV-cache types for both Key and Value MUST use matching bit-widths (`--cache-type-k bf16 --cache-type-v bf16` or matching quant pairs), and `-fa` (FlashAttention) MUST be explicitly enabled to eliminate $O(N^2)$ memory consumption at sequences exceeding $131,072$ tokens.

**WHY**:
Mismatched `--yarn-orig-ctx` and `--rope-scale` parameters relative to the allocated `-c` context length distort the frequency interpolation bands ($\alpha$ and $\beta$ temperature boundaries in YaRN). This causes high-frequency query-key rotary vectors to desynchronize, resulting in total loss of middle-to-long retrieval accuracy ("Needle In A Haystack" failure). Omitting FlashAttention at $1\text{M}$ context forces materialization of quadratic attention matrices ($1,048,576 \times 1,048,576 \times 4\text{ bytes} \approx 4\text{ Terabytes}$ per head), instigating immediate host kernel OOM panics.

**WHEN TO APPLY**:
All deployments extending context windows past base pretraining thresholds using YaRN or Linear RoPE scaling in `llama.cpp`, `vLLM`, or Hugging Face `transformers`.

**VERIFIED IMPLEMENTATION PATTERN**:
```bash
#!/usr/bin/env bash
set -euo pipefail

# Invariant Definition
ORIG_CTX=262144
SCALE=4
TARGET_CTX=$(( ORIG_CTX * SCALE )) # 1048576

# Ensure FlashAttention is supported and enabled
FLASH_ATTN="on"

llama-server \
  -m "./Huihui-Qwen3.8-27B-abliterated-bf16.gguf" \
  --mmproj "./mmproj-model-bf16.gguf" \
  --port 8080 \
  --host 0.0.0.0 \
  -ngl 99 \
  -fa "${FLASH_ATTN}" \
  -c "${TARGET_CTX}" \
  -np 1 \
  --rope-scaling yarn \
  --rope-scale "${SCALE}" \
  --yarn-orig-ctx "${ORIG_CTX}" \
  --override-kv "qwen2.context_length=int:${TARGET_CTX}" \
  --cache-type-k bf16 \
  --cache-type-v bf16 \
  -b 4096 \
  -ub 1024 \
  --jinja
```

**NEGATIVE CONSTRAINT**:
```bash
# ANTI-PATTERN: Mismatched scale factor and unconstrained batching
# FAILS: rope-scale 8 with orig-ctx 262144 implies 2M context, but -c is set to 1048576.
# Missing -fa crashes GPU instantly on long prompts due to O(N^2) memory explosion.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-31T11:45:26.055Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798717526055",
    "title": "[YaRN RoPE Extended Context Co-Design Invariant]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "hf-huihui-ai-huihui-qwen3.8-27b-abliterated-gguf-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "ad1a71145f939d23bee370ec526c4a016341b1459da50b3e61d941b817e487e2"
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
        "Harvested/verified timestamp recorded: 2026-12-31T11:45:26.055Z"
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
  "auth_token": "1990734ef5d7118ea8138f80997a99fc3a7c429482e5a6ce76b2c89d968025df"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
