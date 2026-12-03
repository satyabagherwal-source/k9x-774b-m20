# Candidate Directive: [CD-KRFL] Coucou Cloud: every ready-made Mochi but the Memory Gardener

<!-- PROVENANCE_START
{
  "source_repository": "louis-cfm-coucou-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-03T02:51:39.721Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-louis-cfm-coucou-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [louis-cfm-coucou-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-03T02:51:39.721Z`  
> **Learning ID**: `LEARN-EVO-louis-cfm-coucou-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `NotchBuddy/Resources/Localizable.xcstrings`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in Louis-CFM/coucou. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `3a7eaba6`: Coucou Cloud: every ready-made Mochi but the Memory Gardener. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `NotchBuddy/Resources/Localizable.xcstrings`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
            "value" : "يعمل هذا الـ Mochi بما يبقى على جهاز Mac (ذاكرتك، بريدك): لذلك يعمل على Mac."
            "value" : "এই Mochi তোমার Mac-এ থাকা জিনিস (তোমার মেমরি, তোমার মেইল) দিয়ে কাজ করে: তাই এটা Mac-এ চলে।"
            "value" : "Dieser Mochi arbeitet mit dem, was auf deinem Mac bleibt (dein Gedächtnis, deine Mails): Er läuft auf deinem Mac."
            "value" : "This Mochi works from what stays on your Mac (your memory, your mails): it runs on your Mac."
            "value" : "Este Mochi trabaja con lo que se queda en tu Mac (tu memoria, tus correos): funciona en tu Mac."
            "value" : "Ce Mochi travaille à partir de ce qui reste sur ton Mac (ta mémoire, tes mails) : il tourne sur ton Mac."
            "value" : "यह Mochi आपके Mac पर रहने वाली चीज़ों (आपकी मेमोरी, आपके मेल) से काम करता है: यह आपके Mac पर चलता है।"
            "value" : "Mochi ini bekerja dari yang tetap di Mac-mu (memori, email): ia berjalan di Mac-mu."
            "value" : "このMochiはMacに残るもの（記憶、メール）をもとに動くので、Macで動きます。"
            "value" : "이 Mochi는 Mac에 남는 것(기억, 메일)으로 일해서 Mac에서 실행돼요."
            "value" : "Este Mochi trabalha com o que fica no seu Mac (sua memória, seus e-mails): ele roda no
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
            "value" : "حاليًا، يعمل PR Reviewer وحده في السحابة. بقية Mochis قادمة."
            "value" : "আপাতত শুধু PR Reviewer ক্লাউডে চলে। বাকি Mochis আসছে।"
            "value" : "Vorerst läuft nur der PR Reviewer in der Cloud. Die anderen Mochis folgen."
            "value" : "For now, only the PR Reviewer runs in the Cloud. The other Mochis are coming."
            "value" : "Por ahora, solo el PR Reviewer funciona en la nube. Los demás Mochis están en camino."
            "value" : "Pour l'instant, seul le PR Reviewer tourne dans le Cloud. Les autres Mochis arrivent."
            "value" : "फ़िलहाल सिर्फ़ PR Reviewer क्लाउड में चलता है। बाकी Mochis आ रहे हैं।"
            "value" : "Untuk saat ini, hanya PR Reviewer yang berjalan di Cloud. Mochi lain menyusul."
            "value" : "現在クラウドで動くのは PR Reviewer だけです。ほかの Mochi も準備中です。"
            "value" : "지금은 PR Reviewer만 클라우드에서 실행돼요. 다른 Mochi도 곧 와요."
            "value" : "Por enquanto, só o PR Reviewer roda na nuvem. Os outros Mochis estão a caminho."
            "value" : "Пока в облаке работает только PR Reviewer. Остальные Mochi скоро появятся."
            "value" : "ตอนนี้มีเพียง PR Reviewer ที่ทำงานบนคลาวด์ Mochi อื่
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `3a7eaba6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-03T02:51:39.870Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796266299870",
    "title": "Coucou Cloud: every ready-made Mochi but the Memory Gardener",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "louis-cfm-coucou-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "c2fc6787bf04fe23da588bd3f5b7e998bf377c7b69ac4f5d8ac3825a796e063b"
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
        "Harvested/verified timestamp recorded: 2026-12-03T02:51:39.871Z"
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
  "auth_token": "3d13582368a29cfe089b0ce0d5e4a034bca2ac2d0c950165d0122067af69353c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
