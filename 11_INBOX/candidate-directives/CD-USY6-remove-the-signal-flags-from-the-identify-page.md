# Candidate Directive: [CD-USY6] remove the signal flags from the identify page

<!-- PROVENANCE_START
{
  "source_repository": "bee-san/Ciphey",
  "source_url": "https://github.com/bee-san/Ciphey",
  "source_version": "ed7c5a25",
  "license": "MIT",
  "timestamp": "2026-12-24T18:16:21.006Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-bee-san-ciphey",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [bee-san/Ciphey](https://github.com/bee-san/Ciphey) (Revision: `ed7c5a25`).  
> **License**: MIT | **Timestamp**: `2026-12-24T18:16:21.006Z`  
> **Learning ID**: `learn-github-bee-san-ciphey`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `web/README.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in bee-san/Ciphey. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `f1a046a6`: web): remove the signal flags from the identify page. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `web/README.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
Its idea is the signal: a cipher that is read by looking. By day the colours are
[the signal flags'](https://en.wikipedia.org/wiki/International_maritime_signal_flags) (marine blue
on cool white), by night a signal lamp's (yellow on navy).
- **Motion.** What has just come moves for 200 ms: an answer, a dialog, a notification. Nothing
  moves with `prefers-reduced-motion`.
and Match Device, and for Capptucin, Darcula and Girly Pop: those are other palettes of it. The
other themes start from the plain shapes in `components.css`, `app.css`, `identify.css`,
`language.css` and `ai.css`, and no rule of `default.css` reaches them, so a change to the default
theme goes there. Its rules weigh more than the plain ones: one for all `h2` also beats
`.history__list h2`.

To make the fonts again (25 KB and 15 KB, for every weight), from
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
Its idea is the signal. Ciphey's name flies beside the box on the home page in the
[International Code of Signals](https://en.wikipedia.org/wiki/International_maritime_signal_flags),
one flag for each letter: a cipher that is read by looking. By day the colours are the flags'
(marine blue on cool white), by night a signal lamp's (yellow on navy).
- **Motion.** What has just come moves for 200 ms: an answer, a dialog, a notification. The flags
  are hoisted once, on a first visit. Nothing moves with `prefers-reduced-motion`.
and Match Device, and for Capptucin, Darcula and Girly Pop: those are other palettes of it, without
the flags. The other themes start from the plain shapes in `components.css`, `app.css`,
`identify.css`, `language.css` and `ai.css`, and no rule of `default.css` reaches them, so a change
to the default theme goes there. Its rules weigh more than the plain ones: one for all `h2` also
beats `.history__list h2`.

The two hoists in `src/styles/default/`, down a halyard and along one, were drawn for this site. To
make the fonts again (25 KB and 15 KB, for every weight), from
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `f1a046a6` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-24T18:16:21.004Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798136181004",
    "title": "remove the signal flags from the identify page",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "bee-san/Ciphey",
    "source_uri": "https://github.com/bee-san/Ciphey",
    "source_version": "HEAD",
    "content_hash": "d144875922630d1db26d5f3c3712f8fc8ee9b8c6d878c49dd30bc171842cf826"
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
        "Harvested/verified timestamp recorded: 2026-12-24T18:16:21.004Z"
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
  "auth_token": "184f1d21dd659954301c17e9702c43eb14cbcf33b5dec254ff69a0dd03252df0"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
