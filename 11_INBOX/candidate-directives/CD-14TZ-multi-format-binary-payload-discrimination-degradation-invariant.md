# Candidate Directive: [CD-14TZ] Multi-Format Binary Payload Discrimination & Degradation Invariant

<!-- PROVENANCE_START
{
  "source_repository": "SimonSchubert/Kai",
  "source_url": "https://github.com/SimonSchubert/Kai",
  "source_version": "b071c20c",
  "license": "Apache-2.0",
  "timestamp": "2026-12-05T09:39:38.807Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-simonschubert-kai",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [SimonSchubert/Kai](https://github.com/SimonSchubert/Kai) (Revision: `b071c20c`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-05T09:39:38.807Z`  
> **Learning ID**: `learn-github-simonschubert-kai`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When serializing generic conversation attachments across heterogeneous LLM API contracts, the serializer MUST partition binary payloads into text-coercible buffers and raw binary objects. If an upstream endpoint or fallback model cannot accept multimodality or structured content parts, the pipeline MUST gracefully degrade to plain text strings and discard unsupported binary streams with explicit fallback telemetry.

**WHY**:
Supplying structured multipart content blocks (`[{"type":"text"}, {"type":"image_url"}]`) to text-only endpoints, downstream proxy fallbacks (e.g., GroqCloud free-tier models), or models with context payload size limitations causes upstream HTTP 400 Bad Request or payload rejection crashes.

**WHEN TO APPLY**:
KMP/Multiplatform network layers adapting internal UI attachment representations to diverse upstream REST APIs (OpenAI, Anthropic, Gemini, Groq, Ollama).

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
private fun String.isTextMimeType(): Boolean = 
    startsWith("text/") || 
    this == "application/json" || 
    this == "application/xml" ||
    this == "application/javascript" || 
    this == "application/x-yaml" || 
    this == "application/yaml"

fun History.toOpenAiCompatibleMessage(
    supportsImages: Boolean = true
): OpenAICompatibleChatRequestDto.Message = when (role) {
    History.Role.USER -> {
        val (textPrefix, binaries) = attachments.partitionForMessage()
        val fullText = "$textPrefix$content"
        val imageAttachments = if (supportsImages) {
            binaries.filter { it.mimeType.startsWith("image/") }
        } else {
            emptyList()
        }

        val messageContent: JsonElement = if (imageAttachments.isEmpty()) {
            JsonPrimitive(fullText)
        } else {
            JsonArray(
                buildList {
                    add(buildJsonObject {
                        put("type", "text")
                        put("text", fullText)
                    })
                    for (att in imageAttachments) {
                        add(buildJsonObject {
                            put("type", "image_url")
                            put("image_url", buildJsonObject {
                                put("url", "data:${att.mimeType};base64,${att.data}")
                            })
                        })
                    }
                }
            )
        }
        OpenAICompatibleChatRequestDto.Message(role = "user", content = messageContent)
    }
    else -> /* assistant / tool mapping */ TODO()
}
```

**NEGATIVE CONSTRAINT**:
```kotlin
// ANTI-PATTERN: Forcing multipart structure uniformly onto all downstream endpoints
fun History.toOpenAiCompatibleMessageUnsafe(): OpenAICompatibleChatRequestDto.Message {
    // Crashes text-only models and proxies that do not implement JSON array 'content' parsing
    val contentArray = buildJsonArray {
        add(buildJsonObject { put("type", "text"); put("text", content) })
        attachments.forEach { att ->
            add(buildJsonObject { put("type", "image_url"); /* ... */ })
        }
    }
    return OpenAICompatibleChatRequestDto.Message(role = "user", content = contentArray)
}
```

**VERIFICATION METHOD**:
Property test ensuring that whenever `supportsImages = false`, output message content is an instance of `JsonPrimitive` containing prepended decoded text streams, never `JsonArray`.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-05T09:39:38.806Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796463578806",
    "title": "Multi-Format Binary Payload Discrimination & Degradation Invariant",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "SimonSchubert/Kai",
    "source_uri": "https://github.com/SimonSchubert/Kai",
    "source_version": "HEAD",
    "content_hash": "6534d64bac3a5a4d49750c6a210d2aba74f3f50d4b158f0981c466dc7e645494"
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
        "Harvested/verified timestamp recorded: 2026-12-05T09:39:38.806Z"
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
  "auth_token": "864245cb5464ade22d0a6db93413f57246b0f2189bafa0d031c24b85d7ef2269"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
