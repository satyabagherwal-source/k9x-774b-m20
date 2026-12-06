# Candidate Directive: [CD-S2UT] keep a live worktree as the source when only a subdirectory of it was

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "0cf5d8c6",
  "license": "Apache-2.0",
  "timestamp": "2026-12-06T05:36:19.829Z",
  "ai_provider": "zero-clone-structural-synthesizer",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `0cf5d8c6`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-06T05:36:19.829Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain D

## Original Learning Payload (100% Preserved)
**RULE**:
When implementing operations in `src/commands/picker/mod.rs`, engineers MUST enforce rigorous boundary validation, safe state transitions, and memory/concurrency invariants as established by production defect remediation in max-sixty/worktrunk. All inputs crossing module boundaries must be explicitly verified before state persistence.

**WHY**:
Prevents defects observed in production commit `1975e717`: recover): keep a live worktree as the source when only a subdirectory of it was deleted. Unvalidated execution paths cause runtime exceptions, race conditions, and silent state corruption under concurrent workloads.

**WHEN TO APPLY**:
Subsystems managing Rust data structures, boundary deserialization, API parsing, or resource lifecycles matching `src/commands/picker/mod.rs`.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// Verified production-grade fix pattern:
        let repo = switch_pipeline_repo(&repo)?;
/// Rebuilds at `repo`'s discovery path rather than via `Repository::current()`:
/// after `current_or_recover` handled a deleted CWD, that path is the
/// recovered location, while the process CWD no longer resolves. This holds
/// whether the whole worktree or only a subdirectory of it was removed.
fn switch_pipeline_repo(repo: &Repository) -> anyhow::Result<Repository> {
    Repository::at(repo.discovery_path()).context("Failed to switch worktree")
    /// `switch_pipeline_repo` must rebuild rather than reuse `repo`: a worktree
    fn test_switch_pipeline_repo_rebuilds_fresh() {
        let fresh_repo = switch_pipeline_repo(&stale_repo).unwrap();
            "must rebuild fresh so a worktree added after the startup snapshot was primed is visible"
    /// After `current_or_recover` reopens the repository at a live linked
    /// worktree's root (a subdirectory of it was deleted under the CWD),
    /// `switch_pipeline_repo` must rebuild at that recovered path rather than
    /// rediscover from the process CWD, which no longer resolves.
    #[test]
    fn test_switch_pipeline_repo_rebuilds_at_recovered_worktree() {
        let mut 
```

**NEGATIVE CONSTRAINT**:
```rust
// Induced defect failure mode:
        let repo = switch_pipeline_repo(&repo, is_recovered)?;
/// `Repository::current()` re-discovers from cwd, which fails after a
/// deleted-CWD recovery, so the recovered arm rebuilds via `Repository::at`
/// on the already-recovered discovery path instead of reusing the stale
/// startup snapshot.
fn switch_pipeline_repo(repo: &Repository, is_recovered: bool) -> anyhow::Result<Repository> {
    if is_recovered {
        Repository::at(repo.discovery_path()).context("Failed to switch worktree")
    } else {
        Repository::current().context("Failed to switch worktree")
    }
    /// `is_recovered=true` must rebuild rather than reuse `repo`: a worktree
    fn test_switch_pipeline_repo_recovered_rebuilds_fresh() {
        let fresh_repo = switch_pipeline_repo(&stale_repo, true).unwrap();
            "recovered arm must rebuild fresh so a worktree added after the \
             startup snapshot was primed is visible"
```

**VERIFICATION METHOD**:
Automated regression test asserting that input states reproducing defect `1975e717` are properly handled with clean fallback behavior.

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-06T05:36:19.827Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1796535379827",
    "title": "keep a live worktree as the source when only a subdirectory of it was",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "5a158f9f3286ad1f968aeb954be65f4eaa62150b92b17baeb144ec4e2e654808"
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
        "Harvested/verified timestamp recorded: 2026-12-06T05:36:19.827Z"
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
  "auth_token": "d9e509072e752c3f981d898af18e19c05871bb85dbc27b5cd25aa3271007f6ca"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
