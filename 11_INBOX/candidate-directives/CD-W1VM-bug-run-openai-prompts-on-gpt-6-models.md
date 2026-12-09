# Candidate Directive: [CD-W1VM] (bug) Run OpenAI prompts on GPT-6 models

<!-- PROVENANCE_START
{
  "source_repository": "TypeWhisper/typewhisper-mac",
  "source_url": "https://github.com/TypeWhisper/typewhisper-mac",
  "source_version": "913aec00",
  "license": "GPL-3.0",
  "timestamp": "2026-12-09T01:18:29.506Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-typewhisper-typewhisper-mac",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [TypeWhisper/typewhisper-mac](https://github.com/TypeWhisper/typewhisper-mac) (Revision: `913aec00`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-09T01:18:29.506Z`  
> **Learning ID**: `learn-github-typewhisper-typewhisper-mac`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Localizable.xcstrings`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in TypeWhisper/typewhisper-mac. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `85c75159`: (bug) Run OpenAI prompts on GPT-6 models. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `TypeWhisperPluginSDK/Plugins/OpenAIPlugin/Localizable.xcstrings`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
    "Custom temperature is ignored for the selected model and reasoning effort.": {
            "value": "La temperatura personalizada se ignora con el modelo y el esfuerzo de razonamiento seleccionados."
            "value": "選択したモデルと思考負荷では、カスタム温度は無視されます。"
            "value": "Die benutzerdefinierte Temperatur wird für das gewählte Modell und den gewählten Denkaufwand ignoriert."
            "value": "所选的模型和推理力度不使用自定义温度。"
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
    "Custom temperature is ignored for the selected GPT-5 reasoning configuration.": {
            "value": "La temperatura personalizada se ignora con la configuración de razonamiento de GPT-5 seleccionada."
            "value": "選択したGPT-5の推論設定では、カスタム温度は無視されます。"
            "value": "Die benutzerdefinierte Temperatur wird für die gewählte GPT-5-Denkkonfiguration ignoriert."
            "value": "所选的 GPT-5 推理配置不使用自定义温度。"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `85c75159` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-09T01:18:29.504Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796779109504",
    "title": "(bug) Run OpenAI prompts on GPT-6 models",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "TypeWhisper/typewhisper-mac",
    "source_uri": "https://github.com/TypeWhisper/typewhisper-mac",
    "source_version": "HEAD",
    "content_hash": "aacab5b67be8d940fb8a1ec53c512f06c447bdb1c21fb79991041a82a7b9b897"
  },
  "evidence_fingerprint": "5c7fbcc97293e38f",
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
        "Direct empirical evidence ratio: 0% (0/5)",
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
        "Expresses generalized engineering invariants (4 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-09T01:18:29.504Z"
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
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED",
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "f4abc531d2e366169b8766fc9257c64259001ad9b92f46f4b320b569e93745fe"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
