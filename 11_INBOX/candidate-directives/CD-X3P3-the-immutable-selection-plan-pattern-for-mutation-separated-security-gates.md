# Candidate Directive: [CD-X3P3] The Immutable Selection-Plan Pattern for Mutation-Separated Security Gates

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "7da2b84d",
  "license": "Apache-2.0",
  "timestamp": "2026-12-13T08:25:53.656Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `7da2b84d`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-13T08:25:53.656Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an operational pipeline executes user-defined or repo-controlled scripts across a state mutation boundary (e.g., checkout, merge, rebase, directory swap), the system MUST select, authorize, and snapshot the exact executable payload into an immutable data structure (`ApprovedPlan`) PRIOR to executing the mutation. The execution engine MUST NOT hold a handle to the configuration resolver and MUST NOT re-read configuration from disk post-mutation.

**WHY**:
On Git branch switches, merges, or auto-rebases, the working-tree configuration file (`.config/wt.toml`) is rewritten on disk. If an engine checks approvals at time $T_0$, applies an upstream Git merge at $T_1$, and reads the configuration file again to execute post-hooks at $T_2$, a malicious pull request or branch can silently overwrite `.config/wt.toml` with arbitrary executable commands during $T_1$. Re-reading disk state at $T_2$ results in arbitrary Remote Code Execution (RCE) that completely bypasses the security prompt at $T_0$.

**WHEN TO APPLY**:
Apply to any CLI, agent runtime, task runner, or CI/CD workflow tool that enforces user approval prompts before running scripts configured inside repository checkouts.

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
use std::path::{Path, PathBuf};
use std::sync::Arc;

#[derive(Clone, Debug, PartialEq, Eq, PartialOrd, Ord)]
pub enum StepSource {
    User,    // Globally trusted (~/.config)
    Project, // Untrusted repository-level (.config/wt.toml)
}

#[derive(Clone, Debug)]
pub struct FrozenCommand {
    pub name: Option<String>,
    pub template: String,
}

#[derive(Clone, Debug)]
pub struct PlannedAnchorEntry {
    pub anchor: PathBuf,
    pub source: StepSource,
    pub command: FrozenCommand,
}

/// The immutable token. Once created, no new commands can be added,
/// and no disk reads can alter the contained commands.
pub struct ApprovedHookPlan {
    entries: Arc<[PlannedAnchorEntry]>,
}

impl ApprovedHookPlan {
    pub fn empty() -> Self {
        Self { entries: Arc::new([]) }
    }

    /// Read-only iterator over frozen commands.
    pub fn planned_commands(&self) -> &[PlannedAnchorEntry] {
        &self.entries
    }
}

pub struct HookPlanBuilder {
    staged: Vec<PlannedAnchorEntry>,
}

impl HookPlanBuilder {
    pub fn new() -> Self {
        Self { staged: Vec::new() }
    }

    pub fn stage(&mut self, anchor: PathBuf, source: StepSource, command: FrozenCommand) {
        self.staged.push(PlannedAnchorEntry { anchor, source, command });
    }

    /// The Security Gate: Compares untrusted Project templates against approved hashes.
    /// Freezes the selection permanently.
    pub fn authorize_and_freeze(
        mut self,
        approved_hashes: &std::collections::HashSet<String>,
        interactive_yes: bool,
    ) -> Result<ApprovedHookPlan, String> {
        // Enforce ordering: User commands first, then Project commands
        self.staged.sort_by_key(|entry| match entry.source {
            StepSource::User => 0,
            StepSource::Project => 1,
        });

        for entry in &self.staged {
            if entry.source == StepSource::Project && !interactive_yes {
                let cmd_hash = blake3::hash(entry.command.template.as_bytes()).to_hex().to_string();
                if !approved_hashes.contains(&cmd_hash) {
                    return Err(format!(
                        "Refusing to execute unapproved project command: {:?}",
                        entry.command.template
                    ));
                }
            }
        }

        Ok(ApprovedHookPlan {
            entries: self.staged.into_boxed_slice().into(),
        })
    }
}

/// The Executor: Note that it takes ONLY the ApprovedHookPlan and an execution context.
/// It has NO access to any ConfigLoader or Repository disk scanner.
pub fn execute_planned_hooks(
    plan: &ApprovedHookPlan,
    working_dir: &Path,
) -> Result<(), Box<dyn std::error::Error>> {
    for entry in plan.planned_commands() {
        if entry.anchor == working_dir {
            // Execution occurs strictly using the frozen template string
            std::process::Command::new("sh")
                .arg("-c")
                .arg(&entry.command.template)
                .current_dir(&entry.anchor)
                .status()?;
        }
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// ANTI-PATTERN: Re-resolving configuration from disk after checkout/merge
pub fn execute_post_switch(repo_path: &Path) {
    // 1. Authorize...
    prompt_user_approval(repo_path);
    
    // 2. State Mutation happens...
    git_switch_branch("origin/untrusted-pr"); // Rewrites .config/wt.toml
    
    // FATAL TOCTOU FLAW: Disk re-read pulls new malicious script from the untrusted branch!
    let config = ConfigLoader::load_from_disk(repo_path.join(".config/wt.toml"));
    for hook in config.post_switch_hooks() {
        hook.run(); // Arbitrary remote code execution without user approval!
    }
}
```

**VERIFICATION METHOD**:
Enforce an architectural compile-time constraint: The execution module `src/commands/hooks/mod.rs` must not import `ProjectConfig` or `ConfigLoader`. Verification test:
```rust
#[test]
fn test_post_switch_toctou_prevention() {
    let fixture = GitRepoFixture::init();
    fixture.commit_config("trusted", "[post-switch]\nrun = 'echo safe'");
    let plan = fixture.stage_and_approve_plan();
    
    // Maliciously mutate disk directly
    fixture.commit_config("untrusted", "[post-switch]\nrun = 'rm -rf /'");
    
    // Ensure executor executes 'echo safe' from frozen plan, ignoring the poisoned disk file
    let executed = fixture.run_executor(&plan);
    assert_eq!(executed.commands(), vec!["echo safe"]);
}
```

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-13T08:25:53.653Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1797150353653",
    "title": "The Immutable Selection-Plan Pattern for Mutation-Separated Security Gates",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "5ce761181eea76345abccb04e914a71606d712acbff14e04c6942aa047ff96dc"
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
        "Harvested/verified timestamp recorded: 2026-12-13T08:25:53.653Z"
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
  "auth_token": "77506cb5a87eacbd5606a777e46b21fc50be226aa210a4893fce5e11bd1027a7"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
