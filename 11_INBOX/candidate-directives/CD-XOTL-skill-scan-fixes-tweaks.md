# Candidate Directive: [CD-XOTL] skill+scan fixes/tweaks

<!-- PROVENANCE_START
{
  "source_repository": "nativewind/nativewind",
  "source_url": "https://github.com/nativewind/nativewind",
  "source_version": "3a3765fb",
  "license": "MIT",
  "timestamp": "2026-11-30T11:06:35.625Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-nativewind-nativewind",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [nativewind/nativewind](https://github.com/nativewind/nativewind) (Revision: `3a3765fb`).  
> **License**: MIT | **Timestamp**: `2026-11-30T11:06:35.625Z`  
> **Learning ID**: `learn-github-nativewind-nativewind`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/nativewind-v5-rc2/SKILL.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in nativewind/nativewind. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `472ef4d5`: skill+scan fixes/tweaks. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing JavaScript data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/nativewind-v5-rc2/SKILL.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```javascript
// Verified production-grade fix pattern:
This skill covers four rc.2 changes to native rendering, each now matching the browser. rc.2 has other breaking changes that this skill does not scan for. Each of the four fixes a v5 regression from Nativewind v4 or brings native closer to the web. Apps on Nativewind v4 are unaffected except for `skew-*` combined with `scale-x-*` or `scale-y-*`.
   Pass extra source directories after the app path if components live outside it, such as monorepo packages the app imports. The scanner warns about any `@source` directory in the app's CSS that it did not scan. It skips `.web.*` files and `web:` classes, which render as before. Add `--json` for machine-readable output. The scanner loads the app's own `typescript` package and never changes files.
- **`textinput-padding`**: `py-*`/`px-*` on an input now replaces Android's theme padding (about 21dp across top and bottom), so the input gets smaller. `padding-pair-on-input` marks inputs with matching `pt-N pb-N` or `pl-N pr-N`, which may have been written in place of `py-N`/`px-N` to work around this; check the history (often the v5 migration commit) before proposing `py-N`/`px-N`, since both render the same in rc.2. Re-check inputs whose sizi
```

**NEGATIVE CONSTRAINT**:
```javascript
// Induced defect failure mode:
rc.2 changes four native behaviors so they match the browser. Each one fixes a v5 regression from Nativewind v4 or brings native closer to the web. Apps on Nativewind v4 are unaffected except for `skew-*` combined with `scale-x-*` or `scale-y-*`.
   Pass extra source directories after the app path if components live outside it. Add `--json` for machine-readable output. The scanner loads the app's own `typescript` package and never changes files.
- **`textinput-padding`**: `py-*`/`px-*` on an input now replaces Android's ~21dp theme padding, so the input gets smaller. Remove workarounds like `pt-2 pb-2`, and re-check inputs whose sizing was tuned to make up for it.
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `472ef4d5` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-11-30T11:06:35.623Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796036795623",
    "title": "skill+scan fixes/tweaks",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "nativewind/nativewind",
    "source_uri": "https://github.com/nativewind/nativewind",
    "source_version": "HEAD",
    "content_hash": "82a77f8ff28163fba920a2b21132b562177242c530099241b65b2ceeec1efe65"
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
        "Harvested/verified timestamp recorded: 2026-11-30T11:06:35.623Z"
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
  "auth_token": "d94ef0d66bf3de79db8ae44fdc7cee5fb230d5a6d029a5d46225eb28533d6162"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
