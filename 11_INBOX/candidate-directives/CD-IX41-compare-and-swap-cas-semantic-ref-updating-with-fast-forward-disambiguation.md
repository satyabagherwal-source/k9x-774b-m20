# Candidate Directive: [CD-IX41] Compare-and-Swap (CAS) Semantic Ref Updating with Fast-Forward Disambiguation

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty-worktrunk-learnings",
  "source_url": "unknown",
  "source_version": "HEAD",
  "license": "Open-Source",
  "timestamp": "2026-12-26T11:10:32.547Z",
  "ai_provider": "universal-multi-artifact-distributor",
  "generator_version": "2.0.0-universal",
  "learning_id": "LEARN-EVO-max-sixty-worktrunk-learnings",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty-worktrunk-learnings](unknown) (Revision: `HEAD`).  
> **License**: Open-Source | **Timestamp**: `2026-12-26T11:10:32.547Z`  
> **Learning ID**: `LEARN-EVO-max-sixty-worktrunk-learnings`


## Lifecycle Status
- **Current Status**: `QUARANTINED_REJECT`
- **Rejection / Holding Reason**: Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain H

## Original Learning Payload (100% Preserved)
**RULE**:
When advancing a Git reference (such as pushing or merging across worktrees) via low-level Git ref updates (`git update-ref <ref> <new_sha> <old_sha>`), the client MUST NOT present raw Git ref-lock errors (`cannot lock ref ... is at X but expected Y`) to higher-level agents or users. If the CAS update fails, the client MUST perform an ancestry check (`git merge-base --is-ancestor <current_target_tip> <new_sha>`). If the current tip is NOT an ancestor, it MUST return an explicit `NotFastForward` domain error detailing the diverged commits.

**WHY**:
In multi-agent environments, two agents may attempt to land changes on `main` within milliseconds of each other. If Agent B's CAS update fails because Agent A merged first, raw Git stderr confuses the agent loop, triggering hallucinated repairs or broken worktree drops. Proper CAS error disambiguation tells Agent B precisely what new commits landed, enabling automated rebase/merge loops.

**WHEN TO APPLY**:
Any Git orchestration layer performing direct branch advancement, synthetic merges, or reference updates without a physical working tree checkout.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/commands/worktree/push.rs
use worktrunk::git::{GitError, Repository};

pub fn advance_target_ref_atomic(
    repo: &Repository,
    target_branch: &str,
    old_sha: &str,
    new_sha: &str,
    reflog_msg: &str,
    in_merge_context: bool,
) -> Result<(), GitError> {
    let target_ref = format!("refs/heads/{target_branch}");
    let update_res = repo.run_command(&[
        "update-ref",
        "-m", reflog_msg,
        &target_ref,
        new_sha,
        old_sha,
    ]);

    if let Err(err) = update_res {
        // Disambiguate CAS race condition
        let current_tip = repo.run_command(&["rev-parse", &target_ref])
            .map(|s| s.trim().to_string())
            .unwrap_or_default();

        if !current_tip.is_empty() && !repo.is_ancestor_by_sha(&current_tip, new_sha).unwrap_or(false) {
            let commits_formatted = repo.run_command(&[
                "log",
                "--color=always",
                "--graph",
                "--oneline",
                &format!("{new_sha}..{current_tip}"),
            ]).unwrap_or_default().trim().to_string();

            return Err(GitError::NotFastForward {
                target_branch: target_branch.to_string(),
                commits_formatted,

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:10:32.736Z",
  "decision": "REJECT",
  "decision_reason": "Rejected fail-closed: MISSING_SOURCE_URI: Knowledge has no source URL or locator; NO_EVIDENCE_RECORDS: Knowledge item has zero associated evidence records",
  "recommended_action": "REJECT_FAIL_CLOSED",
  "confidence_score": 0,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 0%). Source=FAIL (UNTRUSTED_EXTERNAL), Evidence=WARN (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283432736",
    "title": "Compare-and-Swap (CAS) Semantic Ref Updating with Fast-Forward Disambiguation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty-worktrunk-learnings",
    "source_uri": "",
    "source_version": "HEAD",
    "content_hash": "e1be014d08b65a5304387fc38799f811cac49cfe8fd20fac7d199541022d50d6"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
        "Explicit WHEN TO APPLY scope defined"
      ]
    },
    "completeness": {
      "status": "PASS",
      "score": 0.85,
      "has_rule": true,
      "has_why": true,
      "has_when": true,
      "missing_fields": [],
      "details": [
        "Preserves normative RULE declaration",
        "Preserves technical rationale (WHY)",
        "Preserves operational boundary (WHEN TO APPLY)"
      ]
    },
    "freshness": {
      "status": "WARN",
      "score": 1,
      "staleness_risk": "MEDIUM",
      "findings": [],
      "details": [
        "Free of known deprecated runtimes (Python 2, Node < 14, Webpack 1-3, React < 16)",
        "Harvested/verified timestamp recorded: 2026-12-26T11:10:32.736Z"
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
  "auth_token": "6e0879c2f1d74d3dcf9efa17a84bcf47972a2519e6457a6881917fe04989528b"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
