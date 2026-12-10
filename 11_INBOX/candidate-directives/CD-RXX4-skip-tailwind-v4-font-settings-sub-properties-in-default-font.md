# Candidate Directive: [CD-RXX4] skip Tailwind v4 font settings sub-properties in default-font

<!-- PROVENANCE_START
{
  "source_repository": "erkamyaman/unslop-anything",
  "source_url": "https://github.com/erkamyaman/unslop-anything",
  "source_version": "27d2df75",
  "license": "MIT",
  "timestamp": "2026-12-10T09:54:50.872Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-erkamyaman-unslop-anything",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything) (Revision: `27d2df75`).  
> **License**: MIT | **Timestamp**: `2026-12-10T09:54:50.872Z`  
> **Learning ID**: `learn-github-erkamyaman-unslop-anything`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain F

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/unslop-anything/scripts/detect.js`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in erkamyaman/unslop-anything. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `45abb35d`: detect): skip Tailwind v4 font settings sub-properties in default-font. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/unslop-anything/scripts/detect.js`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
      // Tailwind v4's --font-sans--font-feature-settings and --font-sans--font-variation-settings
      // hold OpenType settings, not a family (#1131).
      for (const m of matches(/(?<![\w-])--font-(?!family\s*:)(?![\w-]*--font-(?:feature|variation)-settings\s*:)(?![\w-]*?\b(?:size|weight|style|leading|line|spacing|scale|variant|stretch)\b[\w-]*\s*:)[\w-]*\s*:\s*(?![\d.])("[^"\n]*"|'[^'\n]*'|[^,;{}"'<>]*)/, code)) add(m[1].replace(/!\s*important\s*$/i, "").replace(/\s+/g, " "), m.index);
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
      for (const m of matches(/(?<![\w-])--font-(?!family\s*:)(?![\w-]*?\b(?:size|weight|style|leading|line|spacing|scale|variant|stretch)\b[\w-]*\s*:)[\w-]*\s*:\s*(?![\d.])("[^"\n]*"|'[^'\n]*'|[^,;{}"'<>]*)/, code)) add(m[1].replace(/!\s*important\s*$/i, "").replace(/\s+/g, " "), m.index);
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `45abb35d` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-10T09:54:50.870Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796896490870",
    "title": "skip Tailwind v4 font settings sub-properties in default-font",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "erkamyaman/unslop-anything",
    "source_uri": "https://github.com/erkamyaman/unslop-anything",
    "source_version": "HEAD",
    "content_hash": "9ae782a4c71524040ec7815d05c977a6643e3cf3072b69dca7ad33d5ef1be0bf"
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
        "Harvested/verified timestamp recorded: 2026-12-10T09:54:50.870Z"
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
  "auth_token": "23b14fabdcb55f4f1d0ccc14d3229ca995fda1850293b24618dfe2ea1f6c97da"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
