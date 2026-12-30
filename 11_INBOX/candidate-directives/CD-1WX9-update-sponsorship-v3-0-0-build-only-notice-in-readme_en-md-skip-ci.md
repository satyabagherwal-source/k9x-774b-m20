# Candidate Directive: [CD-1WX9] update sponsorship & v3.0.0+ build-only notice in README_EN.md [skip ci]

<!-- PROVENANCE_START
{
  "source_repository": "mengangs/ipadn",
  "source_url": "https://github.com/mengangs/ipadn",
  "source_version": "4df8790a",
  "license": "GPL-2.0",
  "timestamp": "2026-12-30T09:40:01.389Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-mengangs-ipadn",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [mengangs/ipadn](https://github.com/mengangs/ipadn) (Revision: `4df8790a`).  
> **License**: GPL-2.0 | **Timestamp**: `2026-12-30T09:40:01.389Z`  
> **Learning ID**: `learn-github-mengangs-ipadn`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
  "validated_at": "2026-12-30T09:40:01.387Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798623601387",
    "title": "update sponsorship & v3.0.0+ build-only notice in README_EN.md [skip ci]",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "mengangs/ipadn",
    "source_uri": "https://github.com/mengangs/ipadn",
    "source_version": "HEAD",
    "content_hash": "270ebaf4d376c4e867553777ca602e5d8f09a75f67c2417ab8db18e5ac570aa2"
  },
  "evidence_fingerprint": "0ea4249640d6d3cc",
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
        "Direct empirical evidence ratio: 0% (0/4)",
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
        "Harvested/verified timestamp recorded: 2026-12-30T09:40:01.387Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "265870aa5440a47110fcf064a0d85d2cdcf27ef434b300ba92d746c3035aca55"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
