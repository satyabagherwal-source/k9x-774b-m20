# Candidate Directive: [CD-NBM5] Report unavailable provider personas separately from replay regressions

<!-- PROVENANCE_START
{
  "source_repository": "ArchiveBox/ArchiveBox",
  "source_url": "https://github.com/ArchiveBox/ArchiveBox",
  "source_version": "f354d254",
  "license": "MIT",
  "timestamp": "2026-12-21T05:15:41.837Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-archivebox-archivebox",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [ArchiveBox/ArchiveBox](https://github.com/ArchiveBox/ArchiveBox) (Revision: `f354d254`).  
> **License**: MIT | **Timestamp**: `2026-12-21T05:15:41.837Z`  
> **Learning ID**: `learn-github-archivebox-archivebox`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain A

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `.github/workflows/provider-replay.yml`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in ArchiveBox/ArchiveBox. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `fe030f89`: Report unavailable provider personas separately from replay regressions. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Python data structures, boundary deserialization, API parsing, or resource lifecycles matching `.github/workflows/provider-replay.yml`.

**VERIFIED IMPLEMENTATION PATTERN**:
```python
// Verified production-grade fix pattern:
        name: Checkout shared provider test helpers
          # Pin the helpers without overriding the installed plugin recipes.
          ref: 36fdd2ce7aa3d393adfec38a2c3f629fe8f13708
          sparse-checkout: |
            /.github/ci_chrome_sandbox.py
            /.github/ci_provider.py
          # Individual providers can still run when the shared persona is absent.
          if [[ -z "$PROVIDER_AUTH_STORAGE_JSON" ]]; then PROVIDER_AUTH_STORAGE_JSON='{}'; fi
          PYTHONPATH: ${{ github.workspace }}/.provider-ci-helper/.github
          xvfb-run -a uv run --no-cache --no-sync --no-sources pytest -p ci_provider -q -rs "$TEST_PATH" \
```

**NEGATIVE CONSTRAINT**:
```python
// Induced defect failure mode:
        name: Checkout shared Chrome sandbox helper
          # Pin the helper without overriding the installed plugin recipes.
          ref: c765057820240a6e5c145152b4ff387fe091aeb5 # v1.14.106
          sparse-checkout: /.github/ci_chrome_sandbox.py
          : "${PROVIDER_AUTH_STORAGE_JSON:?Missing provider-capture authentication secret}"
          xvfb-run -a uv run --no-cache --no-sync --no-sources pytest -q "$TEST_PATH" \
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `fe030f89` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-21T05:15:41.835Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797830141835",
    "title": "Report unavailable provider personas separately from replay regressions",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "ArchiveBox/ArchiveBox",
    "source_uri": "https://github.com/ArchiveBox/ArchiveBox",
    "source_version": "HEAD",
    "content_hash": "4b83177877f781ab3f080ccb223406e942a9667e442c208eb8417055ec5291c6"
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
        "Harvested/verified timestamp recorded: 2026-12-21T05:15:41.835Z"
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
  "auth_token": "b870cdd07e37ce98d4093c589c687daa964be4c691a250a49a318ae0cbb9f095"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
