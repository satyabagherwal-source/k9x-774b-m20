# Candidate Directive: [CD-331N] Zero-Allocation Model Capability Probing Before Native Engine Initialization

<!-- PROVENANCE_START
{
  "source_repository": "simonschubert-kai-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-05T09:41:09.649Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-simonschubert-kai-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [simonschubert-kai-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-05T09:41:09.649Z`  
> **Learning ID**: `LEARN-EVO-simonschubert-kai-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
Before binding, allocating GPU memory, or executing inference loops against local model bundles or remote LLM endpoints, the runtime MUST probe static metadata/manifests out-of-band to establish capability invariants (context token boundaries, function-calling support, sampling defaults). The engine MUST NOT inject unsupported feature payloads (e.g., tool definitions) into models lacking explicit architectural support.

**WHY**:
Local quantized language models (e.g., Qwen, Gemma, Llama via LiteRT/GGUF) lacking chat templates for tool definitions do not fail gracefully when tools are supplied. They hallucinate synthetic function execution returns directly into the assistant stream, corrupting agent loop execution. Furthermore, pushing sampling defaults (`temperature = 0`, `top_k = 0`) when a bundle declares no opinion collapses non-deterministic generative models into greedy argmax paths.

**WHEN TO APPLY**:
Applies to on-device inference runners (LiteRT, llama.cpp, ONNX Runtime) and dynamic remote LLM provider multiplexers supporting heterogeneous API contracts.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
data class LocalSamplerDefaults(
    val temperature: Float,
    val topK: Int,
    val topP: Float,
)

fun localSamplerDefaultsOrNull(temperature: Float, topK: Int, topP: Float): LocalSamplerDefaults? =
    if (topK > 0 && temperature > 0f) LocalSamplerDefaults(temperature, topK, topP) else null

data class LocalModelCapabilities(
    val supportsFunctionCalling: Boolean,
    val supportsThinking: Boolean,
    val supportsVision: Boolean,
    val supportsAudio: Boolean,
    val sampler: LocalSamplerDefaults?,
)

suspend fun prepareInferencePayload(
    capabilities: LocalModelCapabilities?,
    userMessages: List<InferenceMessage>,
    systemPrompt: String?,
    availableTools: List<LocalTool>,
): PreparedPayload {
    // INVARIANT: Never dispatch tools if model capabilities are statically probed as unsupported.
    // Null capability implies unknown: fail-safe by withholding tools or applying fallback assumptions.
    val effectiveTools = if (capabilities?.supportsFunctionCalling == true) {
        availableTools
    } else {
        emptyList()
    }
    
    return PreparedPayload(
        messages = userMessages,
        systemPrompt = systemPrompt,
        tools = effectiveTools,
        samplerDefaults = capabilities?.sampler
    )
}

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:41:09.802Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796463669802",
    "title": "Zero-Allocation Model Capability Probing Before Native Engine Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "simonschubert-kai-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "6ba0bf4b2e91d77a8bb3164a6321b25d5e487e105953761e0d353be1bc6140bf"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:41:09.802Z"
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
  "auth_token": "969794c6a8e73352a77d96ec003e7f0dc0e7d0d7131631c942ad9ce6fe9492dd"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
