# Candidate Directive: [CD-HZQG] Compare-and-Swap (CAS) Semantic Ref Updating with Fast-Forward Disambiguation

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "b328e036",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T11:09:49.480Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `b328e036`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T11:09:49.480Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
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
                in_merge_context,
            });
        }

        return Err(GitError::PushFailed {
            target_branch: target_branch.to_string(),
            error: format!("Failed to update ref: {}", err),
        });
    }

    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Blindly propagating raw git ref-lock stderr
pub fn unsafe_advance(repo: &Repository, branch: &str, old: &str, new: &str) -> anyhow::Result<()> {
    // If another agent merged first, this crashes with:
    // "fatal: update_ref failed for ref 'refs/heads/main': cannot lock ref..."
    // Leaving calling agents with zero context on whether it was a race or filesystem corruption.
    repo.run_command(&["update-ref", &format!("refs/heads/{branch}"), new, old])?;
    Ok(())
}
```

**VERIFICATION METHOD**:
Run an integration test with two simulated branches diverged from root: commit on Branch A, advance `main` to Branch A, then attempt to advance `main` from Branch B using Branch A's initial base commit. Assert the return type is explicitly `GitError::NotFastForward` and contains the formatted commit diff from Branch A.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:09:49.479Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283389479",
    "title": "Compare-and-Swap (CAS) Semantic Ref Updating with Fast-Forward Disambiguation",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "cfed37946ca21e2771979d773986dab97779055246193fd302cbb053c2471ba1"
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
        "Expresses generalized engineering invariants (3 architectural markers)",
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:09:49.479Z"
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
  "auth_token": "efc2404f25f997557429702690ebbaddd27a11146cf709eaf92f3354f9925f1e"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
