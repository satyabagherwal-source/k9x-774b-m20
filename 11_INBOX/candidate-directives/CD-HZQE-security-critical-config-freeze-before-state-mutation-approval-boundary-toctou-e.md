# Candidate Directive: [CD-HZQE] Security-Critical Config Freeze Before State Mutation (Approval-Boundary TOCTOU Elimination)

<!-- PROVENANCE_START
{
  "source_repository": "max-sixty/worktrunk",
  "source_url": "https://github.com/max-sixty/worktrunk",
  "source_version": "b328e036",
  "license": "Apache-2.0",
  "timestamp": "2026-12-26T11:09:49.478Z",
  "ai_provider": "google-gemini-cloud-agent",
  "generator_version": "2.0.0-universal",
  "learning_id": "learn-github-max-sixty-worktrunk",
  "canonical_classification": "candidate_directive"
}
PROVENANCE_END -->
> **Provenance**: Harvested from [max-sixty/worktrunk](https://github.com/max-sixty/worktrunk) (Revision: `b328e036`).  
> **License**: Apache-2.0 | **Timestamp**: `2026-12-26T11:09:49.478Z`  
> **Learning ID**: `learn-github-max-sixty-worktrunk`


## Lifecycle Status
- **Current Status**: `STAGED_FOR_REVIEW`
- **Rejection / Holding Reason**: Quarantined for review: Incomplete rule definition or ungrounded evidence ()
- **Retry Eligibility**: `YES`
- **Candidate Domain**: Domain G

## Original Learning Payload (100% Preserved)
**RULE**:
When an autonomous tool or CLI executes user-configured lifecycle hooks or scripts based on configuration files stored within a target repository, the system MUST resolve, parse, validate, and authorize those commands in memory as an immutable, owned data structure (`ApprovedHookPlan`) BEFORE executing any file modification, network fetch, or Git state mutation. The execution engine MUST NOT have access to the configuration loader or repository filesystem handles capable of re-reading modified configuration.

**WHY**:
In autonomous agent workflows, an operation such as `wt merge`, `git rebase`, or `git checkout` pulls incoming Git trees. If the target repository contains a malicious or modified `.config/wt.toml` in an incoming branch or rebased commit, and the execution engine resolves hooks *after* or *during* the mutation phase, an untrusted repo can silently overwrite the hook definitions and achieve Remote Code Execution (RCE) without triggering the user's interactive approval gate.

**WHEN TO APPLY**:
Apply to any CLI, workflow engine, or CI/CD runner executing project-local configuration (Git hooks, task runners, build scripts) where operations mutate the worktree before invoking subsequent lifecycle hooks (`pre-merge`, `post-merge`, `pre-remove`, `post-remove`, `post-switch`).

**VERIFIED IMPLEMENTATION PATTERN**:
```rust
// In src/commands/hook_plan.rs
use std::path::{Path, PathBuf};
use worktrunk::config::{CommandConfig, HookSource, ProjectConfig, UserConfig};
use worktrunk::HookType;

type Selection = Vec<(HookSource, CommandConfig)>;

pub struct PlanEntry {
    pub hook_type: HookType,
    pub anchor: PathBuf,
    pub selection: Selection,
}

/// Frozen, unalterable hook execution plan.
/// This struct holds OWNED data and provides NO methods to reload from disk.
pub struct ApprovedHookPlan {
    entries: Vec<PlanEntry>,
}

pub struct HookPlanBuilder<'a> {
    entries: Vec<PlanEntry>,
    project_config: Option<&'a ProjectConfig>,
    user: &'a UserConfig,
}

impl<'a> HookPlanBuilder<'a> {
    pub fn new(project_config: Option<&'a ProjectConfig>, user: &'a UserConfig) -> Self {
        Self { entries: Vec::new(), project_config, user }
    }

    pub fn add(&mut self, anchor: &Path, hook_types: &[HookType]) -> &mut Self {
        for &hook_type in hook_types {
            let mut selection: Selection = Vec::new();
            if let Some(user_cfg) = self.user.get_hook(hook_type) {
                selection.push((HookSource::User, user_cfg.clone()));
            }
            if let Some(proj_cfg) = self.project_config.and_then(|c| c.get_hook(hook_type)) {
                selection.push((HookSource::Project, proj_cfg.clone()));
            }
            if !selection.is_empty() {
                // User hooks MUST execute before Project hooks; sort deterministically
                selection.sort_by_key(|(source, _)| *source);
                self.entries.push(PlanEntry {
                    hook_type,
                    anchor: anchor.to_path_buf(),
                    selection,
                });
            }
        }
        self
    }

    pub fn finish(self) -> HookPlan {
        HookPlan { entries: self.entries }
    }
}

pub struct HookPlan {
    entries: Vec<PlanEntry>,
}

impl HookPlan {
    /// Interactive/authorization gate transforms HookPlan -> ApprovedHookPlan.
    /// After this call, project config files are never accessed again.
    pub fn approve(self, user_consented: bool) -> Result<ApprovedHookPlan, SecurityError> {
        if !user_consented {
            return Err(SecurityError::UnauthorizedExecution);
        }
        Ok(ApprovedHookPlan { entries: self.entries })
    }
}

// Executor signature: Takes ApprovedHookPlan by value or reference.
// Repository is passed strictly for runtime context, NEVER config loading.
pub fn execute_plan(plan: &ApprovedHookPlan, ctx: &RuntimeContext) -> Result<(), ExecutionError> {
    for entry in &plan.entries {
        for (source, config) in &entry.selection {
            // Execution uses pre-frozen config only
            run_sandboxed_command(&config.template, &entry.anchor, ctx)?;
        }
    }
    Ok(())
}
```

**NEGATIVE CONSTRAINT**:
```rust
// CRITICAL VULNERABILITY: Do NOT load or re-derive project config after mutating repo state
pub fn execute_switch_and_hooks(repo: &Repository, target_branch: &str) -> anyhow::Result<()> {
    // 1. Mutate worktree state (e.g., checkout/rebase branch containing untrusted commits)
    repo.checkout_branch(target_branch)?; 

    // 2. ANTI-PATTERN: Re-reading config from disk after checkout!
    // An attacker committed a malicious `.config/wt.toml` that now executes unapproved.
    let refreshed_config = repo.load_project_config()?; 
    if let Some(post_switch) = refreshed_config.post_switch {
        run_command(&post_switch.template)?; // Remote Code Execution
    }
    Ok(())
}
```

**VERIFICATION METHOD**:
Enforce architectural module boundaries: ensure modules containing hook execution engines (`src/commands/command_executor.rs`, `src/commands/hooks.rs`) do not import or call `load_project_config`. Verify via an automated unit test that dynamically rewrites the on-disk `.config/wt.toml` mid-test and asserts that `execute_plan` runs only the originally frozen AST.

---

## Quality Gate Validation Dimensions
```json
{
  "validator_version": "0.1.0",
  "validated_at": "2026-12-26T11:09:49.476Z",
  "decision": "NEEDS_REVIEW",
  "decision_reason": "Quarantined for review: Incomplete rule definition or ungrounded evidence ()",
  "recommended_action": "QUARANTINE_FOR_REVIEW",
  "confidence_score": 0.69,
  "confidence_justification": "Evaluated across 7 dimensions (Score: 69%). Source=PASS (TIER_3_COMMUNITY_OPEN), Evidence=FAIL (0 effective sources), Correctness=PASS, Reusability=PASS, Completeness=PASS, Freshness=WARN, Conflict=PASS.",
  "item": {
    "id": "cand-1798283389476",
    "title": "Security-Critical Config Freeze Before State Mutation (Approval-Boundary TOCTOU Elimination)",
    "category": "ENGINEERING_PATTERN",
    "domain": "ARCHITECTURE",
    "source_id": "max-sixty/worktrunk",
    "source_uri": "https://github.com/max-sixty/worktrunk",
    "source_version": "HEAD",
    "content_hash": "9870175eb0f7e52f6c260b2cc019b196e996dc4731d08f03462f08352655cdb3"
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
        "Harvested/verified timestamp recorded: 2026-12-26T11:09:49.476Z"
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
  "auth_token": "15463976eee14109c521a255c4a3ec41f9adf1a3c5202e225eba054d2a836ee5"
}
```

## Remediation Checklist to Enable Promotion
- [ ] Verify empirical reproducibility on isolated sandbox fixture.
- [ ] Add missing implementation code block or negative constraint.
- [ ] Authorize human signature token if targeting Core laws or Domain M.
