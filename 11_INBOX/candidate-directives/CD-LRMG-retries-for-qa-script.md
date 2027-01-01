# Candidate Directive: [CD-LRMG] retries for qa script

<!-- PROVENANCE_START
{
  "source_repository": "weaviate-weaviate-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2027-01-01T15:06:43.658Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-weaviate-weaviate-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [weaviate-weaviate-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2027-01-01T15:06:43.658Z`  
> **Learning ID**: `LEARN-EVO-weaviate-weaviate-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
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

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2027-01-01T15:06:43.863Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798816003863",
    "title": "retries for qa script",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "weaviate-weaviate-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "a2d05033ab1f8a2ec42d82ef927aa42f049d447d4842c966c97b90a285d803b8"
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
        "Harvested/verified timestamp recorded: 2027-01-01T15:06:43.863Z"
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
  "auth_token": "3a7cb5422e67253bdd2999e643520a0ee214a765536e0785440c22dd49d1c50e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
