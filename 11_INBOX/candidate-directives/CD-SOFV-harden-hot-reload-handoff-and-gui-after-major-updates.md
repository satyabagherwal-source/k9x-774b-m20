# Candidate Directive: [CD-SOFV] harden hot-reload handoff and GUI after major updates

<!-- PROVENANCE_START
{
  "source_repository": "tickernelz/opencode-mem",
  "source_url": "https://github.com/tickernelz/opencode-mem",
  "source_version": "9679605c",
  "license": "MIT",
  "timestamp": "2026-12-08T05:12:08.635Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-tickernelz-opencode-mem",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [tickernelz/opencode-mem](https://github.com/tickernelz/opencode-mem) (Revision: `9679605c`).  
> **License**: MIT | **Timestamp**: `2026-12-08T05:12:08.635Z`  
> **Learning ID**: `learn-github-tickernelz-opencode-mem`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/i18n/README.ar.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in tickernelz/opencode-mem. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `25728209`: harden hot-reload handoff and GUI after major updates. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing TypeScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/i18n/README.ar.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```typescript
// Verified production-grade fix pattern:
  "plugins": ["opencode-mem@3"],
استخدم `opencode-mem@3` ليبقى OpenCode على خط 3.x بدل `@latest`: يثبّت OpenCode
نفسه المكونات المكتوبة `name@latest` (ونطاقات semver) ويعيد تحميلها ساخنًا عند
البدء وكل نحو 24 ساعة، بما في ذلك عبر الإصدارات الرئيسية (`2.x` → `3.0`). مسار
المضيف هذا **لا يقرأ** `autoUpdate` في `opencode-mem.jsonc`. للبقاء على 2.x
استخدم `opencode-mem@2` أو `opencode-mem@latest-2`. إصدار دقيق مثل
`opencode-mem@3.0.4` لا يسحبه OpenCode تلقائيًا.

وبشكل منفصل، مع `autoUpdate: true` (الافتراضي) تحت غلاف OpenCode `@latest` /
نطاق، يمسح المكون الإضافي ذلك المخزن المؤقت عند إصدار npm أحدث **لنفس الإصدار
الرئيسي** ويطلب إعادة التشغيل. هذا الخيار لا يُبقي `@latest` على إصدار رئيسي
أقدم. الأغلفة الدقيقة مثل `opencode-mem@3.0.4` لا يمسحها المكون أيضًا. تُهاجر
المتاجر القديمة عند أول إقلاع 3.0.1+ — انظر
[docs/MIGRATION-3.0.md](docs/MIGRATION-3.0.md).
| `autoUpdate`                                                          | `true`                          | مسح مخزن OpenCode المؤقت لإصدار npm أحدث لنفس الإصدار الرئيسي (لا يمنع المضيف من اتباع `@latest` عبر الإصدارات الرئيسية).                                         |
```

**NEGATIVE CONSTRAINT**:
```typescript
// Induced defect failure mode:
  "plugins": ["opencode-mem@latest"],
مع `@latest` (أو نطاق semver) و`autoUpdate: true` في `opencode-mem.jsonc` (الافتراضي)، يمسح المكون الإضافي تثبيت OpenCode المخزَّن مؤقتًا عندما يتوفر إصدار npm أحدث **لنفس الإصدار الرئيسي** ويطلب منك إعادة التشغيل. الإصدارات الرئيسية (مثل `2.x` → `3.0`) تُعلن دون تطبيق تلقائي — اقرأ [docs/MIGRATION-3.0.md](docs/MIGRATION-3.0.md) وشغِّل أحدث الإصدار الرئيسي السابق مرة واحدة قبل الترقية يدويًا. الإصدارات المثبتة مثل `opencode-mem@2.26.0` لا تُحدَّث تلقائيًا أبدًا.
| `autoUpdate`                                                          | `true`                          | مسح التثبيت المخزّن مؤقتًا لـ OpenCode عند توفر إصدار npm أحدث لنفس الإصدار الرئيسي (الترقية الرئيسية يدوية).                                                       |
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `25728209` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-08T05:12:08.633Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796706728633",
    "title": "harden hot-reload handoff and GUI after major updates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "tickernelz/opencode-mem",
    "source_uri": "https://github.com/tickernelz/opencode-mem",
    "source_version": "HEAD",
    "content_hash": "12d8c4a1fb8ab3b15ff01d6fc558eabb0e4b45a4b61f27cfd15d8086bd69a142"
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
        "Harvested/verified timestamp recorded: 2026-12-08T05:12:08.633Z"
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
  "auth_token": "da2035820c31391b214dbc523df32a0c9a9b3c031c42937bce7c8113630f60c5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
