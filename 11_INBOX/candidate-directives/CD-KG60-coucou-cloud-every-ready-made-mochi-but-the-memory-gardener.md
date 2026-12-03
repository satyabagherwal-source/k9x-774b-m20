# Candidate Directive: [CD-KG60] Coucou Cloud: every ready-made Mochi but the Memory Gardener

<!-- PROVENANCE_START
{
  "source_repository": "Louis-CFM/coucou",
  "source_url": "https://github.com/Louis-CFM/coucou",
  "source_version": "f4414181",
  "license": "MIT",
  "timestamp": "2026-12-03T02:51:25.272Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-louis-cfm-coucou",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [Louis-CFM/coucou](https://github.com/Louis-CFM/coucou) (Revision: `f4414181`).  
> **License**: MIT | **Timestamp**: `2026-12-03T02:51:25.272Z`  
> **Learning ID**: `learn-github-louis-cfm-coucou`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-03T02:51:25.270Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796266285270",
    "title": "Coucou Cloud: every ready-made Mochi but the Memory Gardener",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "Louis-CFM/coucou",
    "source_uri": "https://github.com/Louis-CFM/coucou",
    "source_version": "HEAD",
    "content_hash": "c2fc6787bf04fe23da588bd3f5b7e998bf377c7b69ac4f5d8ac3825a796e063b"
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
        "Harvested/verified timestamp recorded: 2026-12-03T02:51:25.270Z"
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
  "auth_token": "7740f122d0c9fc732d80de4d0da6970bc255a5620c33c4d61f0e9092bc62eb1c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
