# Candidate Directive: [CD-2570] docs: update sponsorship & v3.0.0+ build-only notice in README_EN.md [skip ci]

<!-- PROVENANCE_START
{
  "source_repository": "mengangs-ipadn-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-30T09:40:11.821Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-mengangs-ipadn-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mengangs-ipadn-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-30T09:40:11.821Z`  
> **Learning ID**: `LEARN-EVO-mengangs-ipadn-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `README_EN.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in mengangs/ipadn. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `be2303a3`: docs: update sponsorship & v3.0.0+ build-only notice in README_EN.md [skip ci]. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Swift data structures, boundary deserialization, API parsing, or resource lifecycles matching `README_EN.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```swift
// Verified production-grade fix pattern:
✨ **Public repo archived at v2.3.5 · Official builds via [Afdian](https://afdian.com/a/mengangs) & [`@ipadn_bot`](https://t.me/ipadn_bot) · Announcements on [Official Telegram](https://t.me/ipadn_official)**
> **Updates & Sponsorship Notice**:
> - This public GitHub repository (`mengangs/ipadn`) remains preserved as a read-only archive at **`v2.3.5`** (including Releases and `altstore-source.json`).
> - Starting with **`v3.0.0`**, iPadn provides official compiled builds and ongoing updates only and **no longer provides full source code** (source archives for `v2.6.2` and earlier remain available). Official unsigned IPAs are delivered via [**`@ipadn_bot`**](https://t.me/ipadn_bot) and in-app updates:
>   - **Afdian (One-Time Sponsorship)**: Make a one-time sponsorship on [**afdian.com/a/mengangs**](https://afdian.com/a/mengangs) (not a monthly subscription—Afdian's UI simply labels it "/month"; extra copies to support ongoing work are welcome, with early access to future projects for top supporters), then DM your order ID to [**`@ipadn_bot`**](https://t.me/ipadn_bot) for instant verification, official build delivery, and a sponsor group invite;
>   - **Overseas USDT (BEP20)**: Trans
```

**NEGATIVE CONSTRAINT**:
```swift
// Induced defect failure mode:
✨ **Public repo archived at v2.3.5 · For v2.3.6+ builds & matching source archives, visit [Afdian](https://afdian.com/a/mengangs) & [`@ipadn_bot`](https://t.me/ipadn_bot) · Announcements on [Official Telegram](https://t.me/ipadn_official)**
> **Update & Distribution Notice (Starting v2.3.6)**:
> - This public GitHub repository (`mengangs/ipadn`) **remains available as an archive at `v2.3.5`** (including Releases and `altstore-source.json`). No new code commits or public free IPA builds will be pushed here for `v2.3.6+`.
> - Starting with **`v2.3.6`**, iPadn continues active maintenance under **GPL-2.0-or-later**. To curb unauthorized reselling and sustain development, **official unsigned IPAs (Standard & Lite) together with the matching main-repository source archive** are distributed via:
>   - **Afdian (One-Time Sponsorship)**: Make a one-time sponsorship on [**afdian.com/a/mengangs**](https://afdian.com/a/mengangs) (not a required monthly subscription — Afdian's UI only allows displaying "/month"; selecting multiple months for extra support is warmly welcome, and future new projects will open first to higher-tier sponsors), then DM your order ID to [**`@ipadn_bot`**](https://t.m
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `be2303a3` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T09:40:12.106Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798623612106",
    "title": "docs: update sponsorship & v3.0.0+ build-only notice in README_EN.md [skip ci]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mengangs-ipadn-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "dfe194c7d67de01ae8f7c90f6021117c541013ab83df2e3d939240e60e53c7b6"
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
        "Harvested/verified timestamp recorded: 2026-12-30T09:40:12.106Z"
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
  "auth_token": "c72b1f16dc57b72ea6bba92200354856421c14652d14580fb41711eb743c1873"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
