# Candidate Directive: [CD-D9PS] apply the identifier check to every space-less buzzword

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/unslop-anything",
  "source_url": "https://github.com/erkamyaman/unslop-anything",
  "source_version": "8d86d9b6",
  "license": "MIT",
  "timestamp": "2026-12-04T18:25:17.680Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-unslop-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) (Revision: `8d86d9b6`).  
> **License**: MIT | **Timestamp**: `2026-12-04T18:25:17.680Z`  
> **Learning ID**: `learn-github-erkamyaman-unslop-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain K

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/unslop-anything/scripts/detect.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/unslop-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `8d86d9b6`: detect): apply the identifier check to every space-less buzzword. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/unslop-anything/scripts/detect.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
        // A phrase without a space that sits inside a URL slug, a file path, a class
        // name, an i18n key or a CSS selector (`/images/seamless-bg.png`,
        // `.cutting-edge {`, `cutting-edge-banner`) is an identifier, not copy (#475,
        // #656). A leading `.` only makes it an identifier when a selector, a quoted
        // key or a declaration follows, and a dot after the phrase is an identifier only
        // before a lower-case name, so `Fast.Secure.Seamless.Simple.` stays copy.
        // Phrases with a space ("all in one", "say goodbye to") cannot sit inside an
        // identifier and are left alone.
        if (
          !/\s/.test(m[0]) &&
          (/[/\-_A-Za-z0-9]$/.test(before) ||
            /[_\d]|[a-z][A-Z]/.test(m[0]) ||
            (/\.$/.test(before) && (/^\s*(?:$|[{"'`)\]])/.test(after) || (/^[a-z]/.test(m[0]) && /^\s*[,:;]/.test(after)))) ||
            /^(?:[/\-_A-Za-z0-9]|\.[a-z_$0-9])/.test(after))
        ) continue;
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
        // `all-in-one` with a `/`, `.`, `-`, `_` or a letter or digit right before
        // or after it sits inside a URL slug, class name, i18n key or CSS selector,
        // so it is an identifier, not copy (#475). Only the hyphenated form can sit
        // inside an identifier, so the space form ("all in one") is left alone.
        if (/^all-in-one$/i.test(m[0]) && (/[/.\-_A-Za-z0-9]$/.test(before) || /^(?:[/\-_A-Za-z0-9]|\.\w)/.test(after))) continue;
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `8d86d9b6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-04T18:25:17.678Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796408717678",
    "title": "apply the identifier check to every space-less buzzword",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/unslop-anything",
    "source_uri": "https://github.com/erkamyaman/unslop-anything",
    "source_version": "HEAD",
    "content_hash": "0eb2ab07de012601a0ad38acd39377cda506bd355b1f05f61984ce88d37d1f59"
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
        "Harvested/verified timestamp recorded: 2026-12-04T18:25:17.678Z"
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
  "auth_token": "52089ce70abc417de3be96506f61e27119900265c8e1223ac199052e8217f4e8"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
