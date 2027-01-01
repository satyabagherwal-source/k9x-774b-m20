# Candidate Directive: [CD-LLNP] retries for qa script

<!-- PROVENANCE_START
{
  "source_repository": "weaviate/weaviate",
  "source_url": "https://github.com/weaviate/weaviate",
  "source_version": "9ff0b032",
  "license": "NOASSERTION",
  "timestamp": "2027-01-01T15:06:36.133Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-weaviate-weaviate",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [weaviate/weaviate](https://github.com/weaviate/weaviate) (Revision: `9ff0b032`).  
> **License**: NOASSERTION | **Timestamp**: `2027-01-01T15:06:36.133Z`  
> **Learning ID**: `learn-github-weaviate-weaviate`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `tools/dev/qa_pr.sh`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in weaviate/weaviate. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `4d387e31`: retries for qa script. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `tools/dev/qa_pr.sh`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
  # GitHub only creates the docker report job once the last image build ends,
  # which can take over half an hour on multi-arch branches — so an empty
  # answer from a successful lookup means "still building" and waits
  # unbounded. Only failed gh calls (auth, network, a deleted run) are
  # budgeted: a minute of consecutive failures ends the script instead of
  # retrying forever. Any successful lookup resets the budget.
  FAILED_LOOKUPS=0
  # 7 lookups cover a full minute of 10s sleeps.
  MAX_FAILED_LOOKUPS=7
    if ! JOB_INFO=$(gh run view "$DOCKER_RUN_ID" --repo "$WEAVIATE_REPO" --json jobs \
      --jq '.jobs[] | select(.name | test("^docker report$|^generate-docker-report$"))' 2>/dev/null); then
      FAILED_LOOKUPS=$((FAILED_LOOKUPS + 1))
      if (( FAILED_LOOKUPS >= MAX_FAILED_LOOKUPS )); then
        log "ERROR: looking up Tests run $DOCKER_RUN_ID failed for $(((MAX_FAILED_LOOKUPS - 1) * 10)) seconds straight"
        log "       Check 'gh run view $DOCKER_RUN_ID --repo $WEAVIATE_REPO' by hand — auth, network, or a deleted run."
        exit 1
      fi
      log "  [$(date '+%H:%M:%S')] lookup failed ($FAILED_LOOKUPS/$MAX_FAILED_LOOKUPS); retrying"
    elif [[ -n "$JOB
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
  # Lookups that return nothing also cover failed gh calls (stderr is dropped
  # so it cannot corrupt the JSON). A fresh run legitimately has no docker
  # report job for a while, but 5 minutes of nothing means the lookup itself
  # is broken (auth, repo, network) — fail instead of waiting forever. Any
  # successful lookup resets the budget; a job seen in progress waits unbounded.
  EMPTY_LOOKUPS=0
  # 31 lookups cover a full 5 minutes of 10s sleeps.
  MAX_EMPTY_LOOKUPS=31
    JOB_INFO=$(gh run view "$DOCKER_RUN_ID" --repo "$WEAVIATE_REPO" --json jobs \
      --jq '.jobs[] | select(.name | test("^docker report$|^generate-docker-report$"))' 2>/dev/null || true)

    if [[ -n "$JOB_INFO" && "$JOB_INFO" != "null" ]]; then
      EMPTY_LOOKUPS=0
      EMPTY_LOOKUPS=$((EMPTY_LOOKUPS + 1))
      if (( EMPTY_LOOKUPS >= MAX_EMPTY_LOOKUPS )); then
        log "ERROR: no docker report job visible in Tests run $DOCKER_RUN_ID after $(((MAX_EMPTY_LOOKUPS - 1) * 10 / 60)) minutes"
        log "       Check 'gh run view $DOCKER_RUN_ID --repo $WEAVIATE_REPO' by hand — the lookup may be failing (auth, network)."
        exit 1
      fi
      log "  [$(date '+%H:%M:%S')] docker report job not yet s
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `4d387e31` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T15:06:36.131Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798815996131",
    "title": "retries for qa script",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "weaviate/weaviate",
    "source_uri": "https://github.com/weaviate/weaviate",
    "source_version": "HEAD",
    "content_hash": "7c19fca1b9ffab7629af864e6fa2803a682335c0e6dec3b8d68bbc4bb4b6a6a1"
  },
  "evidence_fingerprint": "f4ebc73b386fdfdf",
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
        "Direct empirical evidence ratio: 0% (0/3)",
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
        "Harvested/verified timestamp recorded: 2027-01-01T15:06:36.131Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "88018cfdbbde339475bbed294b478eb6a2daafcc262251b1be15244e9033d051"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
