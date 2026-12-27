# Candidate Directive: [CD-5XP1] close the gaps of the merge queue before its status is required

<!-- PROVENANCE_START
{
  "source_repository": "pamburus/hl",
  "source_url": "https://github.com/pamburus/hl",
  "source_version": "68c35036",
  "license": "MIT",
  "timestamp": "2026-12-27T23:51:56.629Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-pamburus-hl",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [pamburus/hl](https://github.com/pamburus/hl) (Revision: `68c35036`).  
> **License**: MIT | **Timestamp**: `2026-12-27T23:51:56.629Z`  
> **Learning ID**: `learn-github-pamburus-hl`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
Automated regression test asserting that input states reproducing defect `50e13533` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-27T23:51:56.627Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798415516627",
    "title": "close the gaps of the merge queue before its status is required",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "pamburus/hl",
    "source_uri": "https://github.com/pamburus/hl",
    "source_version": "HEAD",
    "content_hash": "20312996734197eb943ed0016ca2fa1d5bc2bfdbaabe1541916cd81e0e2feb35"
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
        "Harvested/verified timestamp recorded: 2026-12-27T23:51:56.627Z"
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
  "auth_token": "3a8c47b5f150e0ee48588359287a92379e326400e9579f2bc2a535f120a4bf64"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
