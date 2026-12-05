# Candidate Directive: [CD-14TY] Zero-Allocation Model Capability Probing Before Native Engine Initialization

<!-- PROVENANCE_START
{
  "source_repository": "SimonSchubert/Kai",
  "source_url": "https://github.com/SimonSchubert/Kai",
  "source_version": "b071c20c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T09:39:38.806Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-simonschubert-kai",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [SimonSchubert/Kai](https://github.com/SimonSchubert/Kai) (Revision: `b071c20c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T09:39:38.806Z`  
> **Learning ID**: `learn-github-simonschubert-kai`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Blindly passing tools or zeroed sampling configurations to all loaded models
fun executeLocalChat(messages: List<InferenceMessage>, tools: List<LocalTool>, model: LocalModel) {
    // If the model does not support tool calling, it hallucinates results inline!
    // Passing 0.0f temperature forces greedy decoding, destroying creativity where unintended!
    engine.chat(
        messages = messages,
        tools = tools,
        temperature = 0.0f,
        topK = 0
    )
}
```

**VERIFICATION METHOD**:
Verify using automated unit tests ensuring capability manifests block tool payload forwarding:
```kotlin
@Test
fun givenModelWithoutFunctionCalling_whenChatInvoked_toolsAreStripped() = runTest {
    val mockEngine = FakeInferenceEngine(
        capabilities = LocalModelCapabilities(
            supportsFunctionCalling = false,
            supportsThinking = false,
            supportsVision = false,
            supportsAudio = false,
            sampler = null
        )
    )
    val tools = listOf(LocalTool("test_tool", "{}", { "{}" }))
    val payload = prepareInferencePayload(mockEngine.capabilities, emptyList(), null, tools)
    assertTrue(payload.tools.isEmpty(), "Tools must be stripped when function calling is unsupported")
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:39:38.804Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796463578804",
    "title": "Zero-Allocation Model Capability Probing Before Native Engine Initialization",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "SimonSchubert/Kai",
    "source_uri": "https://github.com/SimonSchubert/Kai",
    "source_version": "HEAD",
    "content_hash": "95f030466b9e5f9487f24d5445b308e95b8f858601e1acd432b7b4eaebf04a84"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
  "dimensions": {
    "source_reliability": {
      "status": "PASS",
      "score": 0.6,
      "tier": "TIER_3_COMMUNITY_OPEN",
      "findings": [],
      "details": [
        "Source originates from community open repository",
        "Source version unpinned (HEAD), subject to upstream drift",
        "Cryptographic SHA-256 payload integrity hash present"
      ]
    },
    "evidence_quality": {
      "status": "FAIL",
      "score": 0,
      "corroboration_tier": "INDEPENDENCE_UNVERIFIED",
      "effective_sources": 0,
      "direct_evidence_ratio": 0,
      "findings": [],
      "details": [
        "Direct empirical evidence ratio: 0% (0/3)",
        "Evidence-to-claim lexical alignment: 0%"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:39:38.804Z"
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
    "Empirical evidence records"
  ],
  "limitations": [
    "Staleness risk: MEDIUM"
  ],
  "evidence_references": [
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "ae95af97b262b4ba1f8031a104f4e584cbfd3446999d08aab10334efdbf17f55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
