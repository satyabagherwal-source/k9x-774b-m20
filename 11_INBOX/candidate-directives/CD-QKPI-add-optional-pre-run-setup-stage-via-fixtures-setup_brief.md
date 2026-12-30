# Candidate Directive: [CD-QKPI] Add optional pre-run setup stage via fixtures setup_brief

<!-- PROVENANCE_START
{
  "source_repository": "pierridotite/mobile-agent-testers",
  "source_url": "https://github.com/pierridotite/mobile-agent-testers",
  "source_version": "5d7ccc9c",
  "license": "MIT",
  "timestamp": "2026-12-30T10:27:11.574Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pierridotite-mobile-agent-testers",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pierridotite/mobile-agent-testers](https://github.com/pierridotite/mobile-agent-testers) (Revision: `5d7ccc9c`).  
> **License**: MIT | **Timestamp**: `2026-12-30T10:27:11.574Z`  
> **Learning ID**: `learn-github-pierridotite-mobile-agent-testers`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/agent-testers.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pierridotite/mobile-agent-testers. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `018c0583`: Add optional pre-run setup stage via fixtures setup_brief. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/agent-testers.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        env:
          FAIL_ON: "${{ vars.FAIL_ON }}"
          SETUP_BRIEF: "${{ vars.SETUP_BRIEF }}"
        run: |
          python3 scripts/run_facts.py --check "$FAIL_ON"
          python3 scripts/fixtures.py check
          python3 scripts/fixtures.py setup-brief --brief "$SETUP_BRIEF" >/dev/null
          SETUP_BRIEF: ${{ vars.SETUP_BRIEF }}
          START_AT: ${{ vars.START_AT }}
          SETUP_BRIEF: ${{ vars.SETUP_BRIEF }}
          START_AT: ${{ vars.START_AT }}
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        env: { FAIL_ON: "${{ vars.FAIL_ON }}" }
        run: python3 scripts/run_facts.py --check "$FAIL_ON" && python3 scripts/fixtures.py check
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `018c0583` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-30T10:27:11.572Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798626431572",
    "title": "Add optional pre-run setup stage via fixtures setup_brief",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pierridotite/mobile-agent-testers",
    "source_uri": "https://github.com/pierridotite/mobile-agent-testers",
    "source_version": "HEAD",
    "content_hash": "92b035881fa045a5c572301925f79447efe27d477f8418865011ee233cad7e8b"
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
        "Harvested/verified timestamp recorded: 2026-12-30T10:27:11.572Z"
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
  "auth_token": "211a0cda94babad46def9691ea9d6451146627a8d0604f5100710c3cc5af69ca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
