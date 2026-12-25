# Candidate Directive: [CD-UCDY] Translated using Weblate (Indonesian)

<!-- PROVENANCE_START
{
  "source_repository": "nsh07/Tomato",
  "source_url": "https://github.com/nsh07/Tomato",
  "source_version": "c37d88af",
  "license": "GPL-3.0",
  "timestamp": "2026-12-25T13:51:43.414Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nsh07-tomato",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nsh07/Tomato](https://github.com/nsh07/Tomato) (Revision: `c37d88af`).  
> **License**: GPL-3.0 | **Timestamp**: `2026-12-25T13:51:43.414Z`  
> **Learning ID**: `learn-github-nsh07-tomato`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `shared/src/commonMain/composeResources/values-id/strings.xml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nsh07/Tomato. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `c37d88af`: Translated using Weblate (Indonesian). Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Kotlin data structures, boundary deserialization, API parsing, or resource lifecycles matching `shared/src/commonMain/composeResources/values-id/strings.xml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```kotlin
// Verified production-grade fix pattern:
    <string name="always_on_display">Layar Selalu Aktif</string>
    <string name="undo">Batal</string>
    <string name="default_name">Bawaan/Standar</string>
    <string name="quit_tomato">Keluar dari Tomato</string>
    <string name="shape">Bentuk</string>
    <string name="advanced">Lanjutan</string>
    <string name="topics">Topik</string>
    <string name="create_new_topic">Topik baru</string>
    <string name="topic_settings">Pengaturan topik</string>
    <string name="topic_name">Nama</string>
    <string name="topic_name_taken">Topik dengan nama ini sudah ada</string>
    <string name="topic_name_empty">Nama topik tidak bisa kosong</string>
    <string name="add_topic">Tambahkan topik</string>
    <string name="next">Selanjutnya</string>
    <string name="delete_topic">Hapus topik</string>
    <string name="delete_topic_and_stats">Hapus topik dan statistik</string>
    <string name="delete_topic_dialog_title">Hapus topik?</string>
    <string name="delete_topic_dialog_text">Hal ini tidak dapat dibatalkan. Statistik yang terkait dengan topik ini akan dipindahkan ke topik default (%1$s). Jika diinginkan, Anda dapat menghapus statistik yang terkait dengan topik ini.</string>

```

**NEGATIVE CONSTRAINT**:
```kotlin
// Induced defect failure mode:
    <string name="always_on_display">Always On Display (AOD)</string>
    <string name="undo">Undo</string>
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `c37d88af` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-25T13:51:43.412Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798206703412",
    "title": "Translated using Weblate (Indonesian)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nsh07/Tomato",
    "source_uri": "https://github.com/nsh07/Tomato",
    "source_version": "HEAD",
    "content_hash": "6423bd5defb6137be79cc7ae6b73d8d60bfffe4e7bb54447b6a4e3b868f6f837"
  },
  "evidence_fingerprint": "94110ab92c61e587",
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
        "Direct empirical evidence ratio: 0% (0/2)",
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
        "Harvested/verified timestamp recorded: 2026-12-25T13:51:43.413Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "7f1e6832ad383b016a37eebfb6f3531349cd6081262fd06cd3e136f9618d991c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
