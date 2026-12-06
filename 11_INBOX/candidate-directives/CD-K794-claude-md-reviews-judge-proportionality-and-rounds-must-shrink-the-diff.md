# Candidate Directive: [CD-K794] CLAUDE.md: reviews judge proportionality and rounds must shrink the diff

<!-- PROVENANCE_START
{
  "source_repository": "keybase/client",
  "source_url": "https://github.com/keybase/client",
  "source_version": "59b24b9c",
  "license": "BSD-3-Clause",
  "timestamp": "2026-12-06T20:25:59.992Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-keybase-client",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [keybase/client](https://github.com/keybase/client) (Revision: `59b24b9c`).  
> **License**: BSD-3-Clause | **Timestamp**: `2026-12-06T20:25:59.992Z`  
> **Learning ID**: `learn-github-keybase-client`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `CLAUDE.md`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in keybase/client. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `59b24b9c`: CLAUDE.md: reviews judge proportionality and rounds must shrink the diff. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Go data structures, boundary deserialization, API parsing, or resource lifecycles matching `CLAUDE.md`.

**VERIFIED IMPLEMENTATION PATTERN**:
```go
// Verified production-grade fix pattern:
Before reporting any TS change complete: run `yarn lint:all` and get it clean. Do NOT run `/code-review` while iterating, building, testing, or debugging — only once the change is about to be pushed (commit for a PR, push, or open a PR). At that point, first get both `yarn lint:all` and `yarn test:unit` passing — never review, push, or open a PR with either failing. Then, for any non-trivial PR, run all three reviews against the diff before it is pushed: `/code-review high` (correctness), `/security-review` (security), and a simplification pass (`/simplify`, or read-only review agents for a large stack: duplicated helpers, one-use machinery, dead code, oversized changes). Run each review in a fresh context, never inline in the session that wrote the code: spawn a new `general-purpose` Agent (not a fork) per review and give it only the branch/worktree path, the base ref (`gh pr view --json baseRefName`) and which review to run. Give it no summary of the change, no description of the fixes and no claim of what is safe, because a reviewer that is handed the author's story checks the story instead of the code. The correctness reviewer must also do one adversarial pass: for each `await`
```

**NEGATIVE CONSTRAINT**:
```go
// Induced defect failure mode:
Before reporting any TS change complete: run `yarn lint:all` and get it clean. Do NOT run `/code-review` while iterating, building, testing, or debugging — only once the change is about to be pushed (commit for a PR, push, or open a PR). At that point, first get both `yarn lint:all` and `yarn test:unit` passing — never review, push, or open a PR with either failing. Then, for any non-trivial PR, run all three reviews against the diff before it is pushed: `/code-review high` (correctness), `/security-review` (security), and a simplification pass (`/simplify`, or read-only review agents for a large stack: duplicated helpers, one-use machinery, dead code, oversized changes). Run each review in a fresh context, never inline in the session that wrote the code: spawn a new `general-purpose` Agent (not a fork) per review and give it only the branch/worktree path, the base ref (`gh pr view --json baseRefName`) and which review to run. Give it no summary of the change, no description of the fixes and no claim of what is safe, because a reviewer that is handed the author's story checks the story instead of the code. The correctness reviewer must also do one adversarial pass: for each `await`
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `59b24b9c` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T20:25:59.990Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796588759990",
    "title": "CLAUDE.md: reviews judge proportionality and rounds must shrink the diff",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "keybase/client",
    "source_uri": "https://github.com/keybase/client",
    "source_version": "HEAD",
    "content_hash": "dfa8a1e2fad9858f855e220796a37d3ef7795babdfaddc66113e3edf09482240"
  },
  "evidence_fingerprint": "ece9d10e7392fc66",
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
        "Direct empirical evidence ratio: 0% (0/1)",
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
        "Harvested/verified timestamp recorded: 2026-12-06T20:25:59.990Z"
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
    "EVID-UNSPECIFIED"
  ],
  "auth_token": "79d330b5eabdf06708342c83a3fd2d0bc8b4bc79a37bc8894fbe838ec7da361c"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
