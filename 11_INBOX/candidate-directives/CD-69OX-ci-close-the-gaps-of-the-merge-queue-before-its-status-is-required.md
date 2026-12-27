# Candidate Directive: [CD-69OX] ci: close the gaps of the merge queue before its status is required

<!-- PROVENANCE_START
{
  "source_repository": "pamburus-hl-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-27T23:52:11.900Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-pamburus-hl-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pamburus-hl-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-27T23:52:11.900Z`  
> **Learning ID**: `LEARN-EVO-pamburus-hl-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `scripts/merge-queue.py`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in pamburus/hl. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `50e13533`: ci: close the gaps of the merge queue before its status is required. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `scripts/merge-queue.py`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
again and again, but not while a review runs. Meanwhile, only pull requests that need no review can go ahead. If it
takes too long, one comment tells the person who enabled auto-merge. Someone with write access can add the label
"queue: skip review" to do without a review.
# Begins the comment about it.
LEFT_COMMENT = "This pull request left the merge queue"
        return Step(Kind.LEAVE, "of a problem that only the log of an earlier run names, which was interrupted")
    if not (waiting := unfinished(pr, required)):
    # Later, the checks have passed on this head once. One that runs again, as some do for every label, does not stop
    # the review, and has to pass only before the merge. It has a time limit of its own.
    checking = pr.step == CHECKING
    again = [max(pr.checks[key].started, pr.checks[key].ended) for key in waiting if key in pr.checks]
    since = [pr.status.since] if checking else [time for time in again if time != NEVER]
    if any(now - time > STEP_LIMIT for time in since):
    if not checking:
        return None
    def accept(self, pr: PullRequest) -> None:
        """Let auto-merge merge a pull request, unless somebody has just changed it."""
        if 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
again and again, and only pull requests that need no review can go ahead. If it takes too long, one comment tells the
person who enabled auto-merge. Someone with write access can add the label "queue: skip review" to do without a review.
        return Step(Kind.LEAVE, "an earlier run did not finish taking it out")
    waiting = unfinished(pr, required)
    # Later, the checks have passed on this head once. One that runs again, as some do for every label, does not stop
    # the review, and has to pass only before the merge.
    if not waiting or pr.step != CHECKING:
    if pr.waited(now, STEP_LIMIT):
    if any(now - pr.checks[key].started > STEP_LIMIT for key in waiting if pr.checks[key].started != NEVER):
        return Step(Kind.LEAVE, f"these checks did not finish in time: {names(waiting)}")
```

**VERIFICATION METHOD**:

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T23:52:12.172Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798415532171",
    "title": "ci: close the gaps of the merge queue before its status is required",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pamburus-hl-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "99e89969d7c836b971a0e762f6157110ebd9d5d6ecb267a51fc65410e723987f"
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
        "Harvested/verified timestamp recorded: 2026-12-27T23:52:12.172Z"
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
  "auth_token": "47f47959eecca8f4599e72c0f93a6981ae799609ec61cf02d7c6e0c432f2d483"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
