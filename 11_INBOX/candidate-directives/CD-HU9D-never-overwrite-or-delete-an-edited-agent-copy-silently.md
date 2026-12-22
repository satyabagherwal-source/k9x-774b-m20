# Candidate Directive: [CD-HU9D] never overwrite or delete an edited agent copy silently

<!-- PROVENANCE_START
{
  "source_repository": "xingkongliang/skills-manager",
  "source_url": "https://github.com/xingkongliang/skills-manager",
  "source_version": "3c22d13c",
  "license": "MIT",
  "timestamp": "2026-12-22T12:54:59.953Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-xingkongliang-skills-manager",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [xingkongliang/skills-manager](https://github.com/xingkongliang/skills-manager) (Revision: `3c22d13c`).  
> **License**: MIT | **Timestamp**: `2026-12-22T12:54:59.953Z`  
> **Learning ID**: `learn-github-xingkongliang-skills-manager`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain I

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `skills/manage-skills/SKILL.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in xingkongliang/skills-manager. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `163dec00`: never overwrite or delete an edited agent copy silently. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `skills/manage-skills/SKILL.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
nothing at those paths is deleted, and nothing else in the batch is applied
(`skills sync` is the exception: it deploys the rest, then fails naming the
paths it left).
| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy was edited after it was deployed (a changed file, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
| `is the library's own folder` | `projects undeploy` | the project's skills folder is a link to the library, so removing there would delete the skill itself; `--force` does not change that; the user has to replace that link first |
The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; onl
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
nothing at those paths is deleted, and nothing else in the batch is applied.
| `has content not in the library (it was edited, …)` or `cannot be compared with the library (…)` | `skills undeploy`, `presets undeploy` | the agent's copy holds changes the library lacks (an edit, an added or changed `.gitignore`, any extra file, link or execute bit), or could not be checked; nothing was removed; they can copy what they want to keep out of that folder first, and you rerun with `--force` only if they say the copy can go |
The field is omitted entirely when nothing is held back, so test for its presence rather than for an empty array. `refreshed: false` *with* `held_back_removals` is **not a failure and not something to retry** — the skill is untouched and still on its old version. Show the user the listed paths and ask. There is no CLI flag to override this; only the desktop app can confirm and proceed, because only a person can say those files are expendable. The paths are prefixed with where they live (`library`, or an agent key for a deployed copy).
Note what this does *not* cover: a file the user edited that the new version also ships is reported as surviving, because its path surviv
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `163dec00` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-22T12:54:59.950Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797944099950",
    "title": "never overwrite or delete an edited agent copy silently",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "xingkongliang/skills-manager",
    "source_uri": "https://github.com/xingkongliang/skills-manager",
    "source_version": "HEAD",
    "content_hash": "c72d28a68fc71c0a0dd2107d5969a562ae4c3c4bec6f4d65f90c057424a84f7a"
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
        "Harvested/verified timestamp recorded: 2026-12-22T12:54:59.950Z"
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
  "auth_token": "373359ad2d7b16b2691bc74b265c59c3124ea4562dac8e16cc878049f1d4f392"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
